# 🔐 Linux Permission Audit (Practical)

A hands-on Linux security practical focused on identifying risky file permissions and explaining their security impact.  
This project demonstrates how misconfigured permissions (e.g., world-writable files and SUID binaries) can increase the risk of tampering or privilege escalation.

## What I Did
- Reviewed user and group context
- Created sample files with secure vs insecure permissions
- Identified world-writable files
- Identified SUID binaries
- Documented security findings and recommendations

## Key Concepts
- **Least privilege**
- **World-writable files** (`chmod 777`) → high tampering risk
- **SUID binaries** (`-4000`) → potential privilege escalation if vulnerable

## How to Reproduce (WSL/Linux)
```bash
mkdir test_files
touch test_files/secure.txt test_files/insecure.txt
chmod 600 test_files/secure.txt
chmod 777 test_files/insecure.txt
ls -l test_files

find / -perm -0002 -type f 2>/dev/null | head
find / -perm -4000 -type f 2>/dev/null

