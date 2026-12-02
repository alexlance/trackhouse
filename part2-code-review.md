# Security Review of PR #1842

## 1. Triage Scanner Report

### 1.1 [HIGH] SQL injection in `ShareLinkViewSet.search`

**Finding:** User-controlled `q` is interpolated directly into raw SQL.

**Assessment: Confirmed.**

The query should use Django's ORM or parameterised SQL. For example:

```
ShareLink.objects.filter(
    org_id=request.user.org_id,
    title__icontains=q
)
```

### 1.2 [HIGH] Hardcoded secret in `settings/prod.py`

**Finding:** `SECRET_KEY` is defined in `settings/prod.py`.

**Assessment: False positive.**

The secret is sourced from the environment, not hardcoded in the repository.

### 1.3 [MEDIUM] Server-Side Request Forgery (SSRF) in `import_artwork`

**Finding:** A user-supplied URL is fetched server-side.

**Assessment: Valid.**

The endpoint allows arbitrary URLs to be fetched by the application,
potentially exposing internal services or infrastructure.

The content-type check is also insufficient. A remote host can return an
arbitrary `Content-Type` header regardless of the actual content of the
response body.

### 1.4 [MEDIUM] Open redirect in `open_share`

**Finding:** `HttpResponseRedirect` uses a potentially user-influenced destination.

**Assessment: Needs further investigation.**

In theory, the signed token should prevent the destination from being
manipulated without invalidating the signature.

However, I don't understand why a public endpoint needs a signed identifier in
the first place. Are these intended for authenticated users, or are they public
links?

The intended authentication and authorisation model needs clarification.

### 1.5 [LOW] TLS verification disabled

**Finding:** `requests.get()` is called without explicitly specifying certificate verification.

**Assessment: Low concern, but worth addressing.**

This is not necessarily a vulnerability in the current implementation, as
Requests verifies TLS certificates by default. However, certificate
verification should remain enabled as a security best practice.

### 1.6 [LOW] Long-lived presigned URLs

**Finding:** Download links are valid for seven days.

**Assessment: Needs further investigation.**

This may be acceptable, depending on the intended use-case. More information is
needed about how these links are used and what an appropriate expiry period
would be.

### 1.7 [INFO] Unauthenticated endpoint

**Finding:** `open_share` uses `AllowAny`.

**Assessment: Potentially acceptable.**

Presumably, this is intentional if share links are designed to be publicly
accessible. The important question is whether the signed token provides
sufficient access control and whether the requested resources are properly
restricted to the shared content.

---

## 2. Additional Security Findings

The following are additional findings that I identified beyond those reported by the scanner.

### 2.1 [HIGH] Missing organisation-level isolation in `ShareLinkViewSet`

**Finding:** The queryset does not restrict results to the authenticated user's organisation.

```
class ShareLinkViewSet(viewsets.ModelViewSet):
    ...
    queryset = ShareLink.objects.all()
```

**Exploit scenario:**

An authenticated user from organisation A could potentially retrieve, modify or
delete ShareLinks belonging to organisation B by guessing or obtaining their
database IDs.

### 2.2 [HIGH] IDOR in public track retrieval

**Finding:** The public endpoint allows arbitrary track IDs to be supplied
without validating their relationship to the shared playlist.

```
track = Track.objects.get(pk=request.GET["track"])
```

**Exploit scenario:**

A recipient of a legitimate share link could modify the `track` query parameter
to request a track belonging to another organisation.

**Suggested remediation:**

```
track = Track.objects.get(
    pk=request.GET["track"],
    playlists=link.playlist,
    org=link.org
)
```

This ensures the requested track belongs to the organisation and playlist
associated with the share link.

### 2.3 [HIGH] Mass assignment through ShareLinkSerializer

**Finding:** The serializer exposes every model field through `fields =
"__all__"`.

This allows clients to potentially supply fields that should be controlled
server-side, including `org`, `created_by`, and `revoked`.

**Suggested remediation:**

Explicitly define the fields that clients are permitted to supply:

```
class ShareLinkSerializer(serializers.ModelSerializer):
    class Meta:
        model = ShareLink
        fields = ["id", "playlist", "title", "allow_download"]
        read_only_fields = ["id"]
```

Populate organisation ownership and creator information server-side:

```
def perform_create(self, serializer):
    serializer.save(
        created_by=self.request.user,
        org=self.request.user.org
    )
```

The serializer should also validate that the supplied playlist belongs to the
user's organisation.

---

## 3. Decision

**Block. Changes required before merge.**

The identified security issues need to be addressed before this PR is approved.

The primary concerns are SQL injection, missing organisation-level isolation,
and the ability to retrieve arbitrary tracks through the public share endpoint.

Other findings can be investigated and prioritised separately, depending on the
intended functionality and associated risk.

---

## 4. Fix the Two Most Important Issues

### A. Organisation isolation

The `ShareLinkViewSet` currently extends DRF's `ModelViewSet` directly.

Introduce a reusable organisation-scoped base ViewSet that overrides `get_queryset()`:

```
class OrgScopedViewSet(viewsets.ModelViewSet):
    def get_queryset(self):
        return self.queryset.filter(
            org=self.request.user.org
        )


class ShareLinkViewSet(OrgScopedViewSet):
    serializer_class = ShareLinkSerializer
    permission_classes = [permissions.IsAuthenticated]
    queryset = ShareLink.objects.all()
```

This ensures that standard ViewSet operations and custom actions using
`self.get_object()` are restricted to the authenticated user's organisation.

### B. Unsafe use of user input

Replace the raw SQL search query with Django's ORM:

```
ShareLink.objects.filter(
    org_id=request.user.org_id,
    title__icontains=q
)
```

This removes the SQL injection vulnerability while retaining organisation-level
filtering.

The public track retrieval endpoint should also validate that the requested
track belongs to the shared playlist and organisation, as described in section
2.2.

---

## 5. Preventing This Class of Bug From Reoccurring

Introduce a reusable `OrgScopedViewSet` that automatically scopes querysets to
the authenticated user's organisation.

Make this the standard base class for organisation-owned resources, rather than
relying on individual developers to remember to implement tenant isolation in
every endpoint.

Complement this with organisation-aware serializer validation to prevent
cross-organisation foreign key assignments, and explicit authorisation checks
in public endpoints where there is no authenticated user context.

Add automated organisation-isolation tests to verify that users cannot list,
retrieve, modify or delete another organisation's resources, or create
references to another organisation's objects.



