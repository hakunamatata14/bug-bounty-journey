# YouTube Security Research

## Program
Google Vulnerability Reward Program (VRP)

## Target
YouTube Web Application

## Research Category
Broken Access Control / IDOR

## Research Objective
Understand how YouTube controls access to public and user-owned playlists.

## Research Boundaries
- Use only public pages and researcher-owned resources.
- Do not access other users' private data.
- Do not modify or delete resources belonging to others.
- Follow Google VRP testing restrictions.
- Stop if unexpected sensitive information appears.

## Initial Reconnaissance

### Public Playlists Page
- Endpoint: GET /feed/playlists
- Host: www.youtube.com
- Response: HTTP/2 200 OK
- Authentication: Signed-out browsing
- Observation: Public playlists page loaded successfully.

## Security Assessment
No vulnerability identified.

## Next Steps
- Map normal playlist-related requests.
- Identify relevant public playlist features.
- Verify exact feature and endpoint eligibility before testing.

## Evidence
Pending

