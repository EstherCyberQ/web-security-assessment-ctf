# Web Security Assessment — CTF Lab

**Academic security assessment · WordPress · Credential management · Access control**

I assessed a virtual machine in an authorized capture-the-flag lab. I documented weaknesses in the web application and host configuration, assessed their combined impact, and proposed remediation priorities.

## Key findings

| Finding | Impact | Recommended remediation |
| --- | --- | --- |
| Remote code execution in the web application | The application weakness allowed unauthorized commands to run in the context of the web service. | Fix the vulnerable component, review the privileges of the web service, and verify the fix in a follow-up assessment. |
| Exposed environment configuration | A publicly accessible configuration file revealed sensitive information. | Remove configuration files from publicly served paths, rotate exposed secrets, and verify that deployment rules exclude these files. |
| Credential reuse | Reused credentials increased the scope of access after the initial compromise. | Use unique credentials for each service, rotate affected secrets, and review where those credentials were used. |
| Insecure permissions | Weak permissions increased the impact of the initial access. | Review ownership and permissions on sensitive files and services, then apply least privilege. |

## Remediation priorities

1. Fix the web application weakness and review the service account's privileges.
2. Remove exposed configuration files and rotate affected credentials.
3. Review credential reuse and permissions across the environment.
4. Retest the affected controls and review logs for evidence of unauthorized access.

## Scope

The assessment was limited to the virtual machine provided for the academic CTF. The findings and recommendations reflect the lab configuration.
