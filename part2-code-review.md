# Security Review of PR #1842

## 1. Review SecBot Report

### 1.1 [HIGH] SQL injection in `ShareLinkViewSet.search`

**Assessment: Confirmed.**

User-controlled `q` is interpolated directly into raw SQL.

Use Django's ORM instead:

```python
ShareLink.objects.filter(
    org_id=request.user.org_id,
    title__icontains=q
)
```

### 1.2 [HIGH] Hardcoded secret in `settings/prod.py`

**Assessment: False positive.**

`SECRET_KEY` is sourced from the environment.

### 1.3 [MEDIUM] SSRF in `import_artwork`

**Assessment: Valid.**

The application fetches arbitrary user-supplied URLs. This could expose
internal services or infrastructure.

The content-type check is insufficient: a remote host can return any
`Content-Type` header regardless of the actual response body.

### 1.4 [MEDIUM] Open redirect in `open_share`

**Assessment: Needs investigation.**

The signed token should prevent manipulation of its contents without
invalidating the signature.

However, the intended authentication model needs clarification. Why does a
public endpoint require a signed identifier? Are these authenticated users or
public share links?

### 1.5 [LOW] TLS verification

**Assessment: Low concern.**

Requests verifies TLS certificates by default. Explicitly retaining certificate
verification is good practice.

### 1.6 [LOW] Seven-day presigned URLs

**Assessment: Needs investigation.**

Potentially acceptable, but the intended use-case and appropriate expiry period
need clarification.

### 1.7 [INFO] Unauthenticated `open_share` endpoint

**Assessment: Potentially acceptable.**

Likely intentional if share links are public. The important requirement is
restricting access to the content actually shared.

---

## 2. Additional Security Findings

### 2.1 [HIGH] Missing organisation isolation

```python
queryset = ShareLink.objects.all()
```

The ViewSet exposes all organisations' ShareLinks to authenticated users.

**Exploit:** A user from organisation A could retrieve, modify or delete organisation B's links by ID.

### 2.2 [HIGH] IDOR in public track retrieval

```python
track = Track.objects.get(pk=request.GET["track"])
```

There is no validation that the requested track belongs to the shared playlist.

**Exploit:** A recipient could modify the track ID to access another organisation's assets.

Suggested fix:

```python
track = Track.objects.get(
    pk=request.GET["track"],
    playlists=link.playlist,
    org=link.org
)
```

### 2.3 [HIGH] Mass assignment through serializer

```python
fields = "__all__"
```

This potentially allows clients to assign sensitive fields such as `org`,
`created_by` and `revoked`.

Explicitly whitelist writable fields:

```python
class Meta:
    model = ShareLink
    fields = ["id", "playlist", "title", "allow_download", "revoked"]
    read_only_fields = ["id", "org", "created_by"]
```

### 2.4 [MEDIUM] Insufficient user input validation

Several user-controlled inputs are used without adequate validation:

- `q` in `search`: interpolated directly into SQL, creating SQL injection. Use
  parameterised queries or Django's ORM. Consider limiting input length.
- `playlist` in the serializer: must be validated to ensure it belongs to the
  authenticated user's organisation.
- `url` in `import_artwork`: arbitrary URLs are fetched server-side. Validate
  the URL scheme and destination, enforce response size limits.
- Image content: checking the `Content-Type` header is insufficient. Validate
  the actual image data before uploading.
- `track` in `open_share`: validate that the supplied track ID belongs to the
  shared playlist and organisation.

These issues create injection, SSRF and unauthorised object access risks.


---

## 3. Decision

**Block. Changes required before merge.**

SQL injection, missing organisation isolation and arbitrary track access need
to be addressed before approval.

Other findings can be investigated and prioritised separately.

---

## 4. Fix the Two Most Important Issues

### A. Organisation isolation

Introduce a reusable organisation-scoped ViewSet that ensures the Org
is a user's org.

```python
class OrgScopedViewSet(viewsets.ModelViewSet):
    def get_queryset(self):
        return self.queryset.filter(
            org=self.request.user.org
        )
    def perform_create(self, serializer):
        serializer.save(
            org=self.request.user.org,
            created_by=self.request.user,
        )


class ShareLinkViewSet(OrgScopedViewSet):
    serializer_class = ShareLinkSerializer
    permission_classes = [permissions.IsAuthenticated]
    queryset = ShareLink.objects.all()
```

This automatically scopes standard CRUD operations and custom actions using
`self.get_object()`.

### B. Unsafe user input

Replace raw SQL with the Django ORM:

```python
ShareLink.objects.filter(
    org_id=request.user.org_id,
    title__icontains=q
)
```

Also validate playlist membership and organisation ownership in the public
track retrieval endpoint.

---

## 5. Preventing Recurrence

Introduce a reusable `OrgScopedViewSet` as the standard base class for
organisation-owned resources.

Add automated organisation-isolation tests to ensure users cannot list,
retrieve, modify or delete another organisation's resources, or create
references to another organisation's objects.

Note: these BOLA/IDOR/Org level mechanisms could also be implemented at
the database level using row-level constraints or diabolocial database
triggers. Depending on what the established procedure is.


