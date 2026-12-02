# Local Subnet IP Scanner Script

A high-performance, multi-threaded subnet scanning utility written in pure Python. Perfect for quick network audits, inventory checks, and homelab reconnaissance without relying on external system packages like `nmap`.

## Prerequisites
- Python 3.8+
- Standard library modules only (`socket`, `concurrent.futures`)

## Python Script (`subnet_scanner.py`)

```python
import socket
import concurrent.futures
import sys

def check_host(ip):
    """Attempt a TCP connection to common port 80 to verify host status."""
    try:
        s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        s.settimeout(0.4)
        s.connect((ip, 80))
        s.close()
        return ip, True
    except (socket.timeout, socket.error):
        return ip, False

def scan_subnet(subnet_prefix):
    print(f"[+] Scanning subnet {subnet_prefix}.1-254...")
    active_hosts = []
    
    with concurrent.futures.ThreadPoolExecutor(max_workers=64) as executor:
        futures = {executor.submit(check_host, f"{subnet_prefix}.{i}"): i for i in range(1, 255)}
        for future in concurrent.futures.as_completed(futures):
            ip, is_active = future.result()
            if is_active:
                print(f"[+] Active Host: {ip}")
                active_hosts.append(ip)
                
    print(f"[+] Scan complete. Found {len(active_hosts)} active hosts.")

if __name__ == "__main__":
    prefix = sys.argv[1] if len(sys.argv) > 1 else "192.168.1"
    scan_subnet(prefix)
```

## Execution

Run the script directly from your terminal:

```bash
python3 subnet_scanner.py 192.168.1
```