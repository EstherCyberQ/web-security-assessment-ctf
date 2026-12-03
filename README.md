# Web Security Assessment — CTF Lab

**Academic security assessment · WordPress · Credential exposure · Access control**

I assessed a virtual machine in an authorized capture-the-flag lab. I documented exposed services, reviewed weaknesses in the web application and host configuration, and prioritized remediation based on their combined impact.

## Service discovery

The initial scan identified SSH and HTTP services. The HTTP output also listed two entries from `robots.txt`, which I treated as leads for the configuration review.

![Nmap output showing SSH and HTTP services with the target IP redacted](./ctf-service-discovery.webp)

*The service inventory provided a starting point for the assessment.*

## Key findings

| Finding | Impact | Recommended remediation |
| --- | --- | --- |
| Command-execution code in a WordPress theme file | The code could allow operating system commands to run with the privileges of the web service. | Remove unauthorized code, restore the theme from a trusted copy, restrict theme editing, and review the web service account's privileges. |
| Exposed environment configuration | A publicly accessible configuration file revealed sensitive information. | Move configuration files outside publicly served paths, rotate exposed secrets, and verify that deployment rules exclude these files. |
| Credential reuse | Reused credentials increased the scope of access after the initial compromise. | Use unique credentials for each service, rotate affected secrets, and review where those credentials were used. |
| Insecure permissions | Weak permissions increased the impact of the initial access. | Review ownership and permissions on sensitive files and services, then apply least privilege. |

### WordPress theme evidence

![WordPress theme editor showing the affected PHP file with the command-execution block redacted](./wordpress-theme-editor.webp)

*The screenshot identifies the affected theme file. The command-execution block is redacted in this public summary.*

## Remediation priorities

1. Restore the affected WordPress theme from a trusted copy and restrict who can edit theme files.
2. Remove exposed configuration files and rotate affected credentials.
3. Review credential reuse and permissions across the environment.
4. Retest the affected controls and review relevant logs for evidence of unauthorized changes.

## Scope

The assessment was limited to the virtual machine provided for the academic CTF. The findings and recommendations reflect the lab configuration.
