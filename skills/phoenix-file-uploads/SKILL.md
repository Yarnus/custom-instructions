# Phoenix File Uploads

## Use this skill when

- The change involves LiveView uploads, multipart uploads, temporary files, external storage, or file cleanup.
- You need to validate uploaded content or define a file lifecycle.
- You are changing how files are stored, served, or referenced.

## Do not use this skill when

- The task is only about rendering existing file URLs.
- The change is a generic background job concern with no upload handling.
- The work is only about frontend styling around an already-correct upload flow.

## Workflow

- Decide where the upload enters the system and which server-side code owns validation and persistence.
- Validate type, size, count, and lifecycle on the server, regardless of client hints.
- Generate server-controlled filenames or keys and keep storage paths explicit.
- Keep temporary-file consumption, persistence, and cleanup behavior deliberate.
- If uploads are handed off to external storage, keep the trust boundary and cleanup path explicit.

## Checklist

- Client filename, MIME type, and path are not trusted as authoritative.
- Accepted types and size limits are enforced server-side.
- Temporary files and failed uploads have a cleanup story.
- Persisted metadata matches the storage lifecycle the app actually uses.
- Download or serving paths do not allow traversal or accidental exposure.

## Validation

- Exercise the upload flow with at least one valid file and one rejected file.
- Verify cleanup and final file availability for the storage path that changed.
- If the change affects user-controlled content or serving, follow with the security review skill.
