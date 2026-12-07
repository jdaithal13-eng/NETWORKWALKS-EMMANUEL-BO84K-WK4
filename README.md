# NETWORKWALKS-EMMANUEL-BO84K-WK4
# Week 4 Security Lab Report

## 1. Summary

The authorized training exercise demonstrated how weaknesses in login handling, database query construction, file access controls, PDF handling, and backup exposure can combine to reveal sensitive information.

This report summarizes the issues and recommended fixes. It intentionally excludes sensitive records, credentials, recovered passwords, and exploit payloads.

## 2. Scope

The assessment followed the Mediroza General Hospital scenario provided for the NetworkWalks educational lab. Testing was limited to the scope and materials described by the exercise.

## 3. Findings

| ID | Finding | Risk stated in lab | Recommended remediation |
|---|---|---|---|
| F-01 | Login responses disclose whether a username exists. | Medium | Return the same general error for an unknown username and an incorrect password. Apply rate limits and monitor repeated login attempts. |
| F-02 | Authentication is vulnerable to SQL injection. | Critical | Use parameterized queries or prepared statements. Avoid building database queries by concatenating user input. |
| F-03 | Sensitive reports may be reachable after authentication is bypassed. | High | Enforce authorization on every file request. Store sensitive documents outside the public web root or serve them through an access-controlled application. |
| F-04 | PDF passwords are weak enough to be recovered using wordlists. | High | Prefer access-controlled document delivery. Where PDF encryption is necessary, use strong, unique passwords and communicate them securely. |
| F-05 | A PDF contains metadata that reveals internal context. | Medium | Remove unnecessary metadata before distribution and review files before release. |
| F-06 | A public folder exposes a database backup and allows directory listing. | Critical | Disable directory listing. Remove backups from public folders, restrict access, and review web-server configuration for similar exposures. |
| F-07 | The exposed backup contains confidential staff and shareholder information. | Critical | Keep backups in protected storage, restrict access by role, encrypt them at rest, and establish secure retention and deletion procedures. |

## 4. Overall recommendations

1. Fix the authentication query handling and add regression checks.
2. Review all login and password-reset responses for account enumeration.
3. Check that each sensitive report request verifies the user's authorization.
4. Search public web directories and deployment artifacts for backups or confidential files.
5. Disable directory browsing unless there is a documented business need.
6. Establish a process for removing metadata from documents before publication.
7. Treat exposed personal or financial information as a data-handling incident and follow the organization's response process.

## 5. Conclusion

The exercise showed how multiple moderate and critical weaknesses can form a chain that increases the impact of an initial access issue. Secure query handling, consistent authentication responses, per-request authorization, and protected backup storage are key controls for preventing this type of exposure.

## 6. Responsible use

This report describes an authorized educational exercise. Do not test systems without explicit permission from their owner.
