# Local Subnet Ping Scanner

A lightweight, multi-threaded Python script designed for systems administrators and homelabbers to quickly discover active IP addresses across local subnets without relying on heavy external libraries like Scapy.

## Prerequisites
- Python 3.8+
- Standard system utilities (`ping`)

## Python Script (`subnet_scanner.py`)

```python
import subprocess
import ipaddress
import concurrent.futures
import sys

def ping_host(ip):
    # Ping single IP with 1 second timeout
    cmd = ['ping', '-c', '1', '-W', '1', str(ip)]
    res = subprocess.run(cmd, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
    if res.returncode == 0:
        print(f'[+] Active Host: {ip}')

def scan_network(network):
    net = ipaddress.ip_network(network, strict=False)
    print(f'[*] Scanning {net}...')
    with concurrent.futures.ThreadPoolExecutor(max_workers=50) as ex:
        ex.map(ping_host, net.hosts())
    print('[*] Scan complete.')

if __name__ == '__main__':
    target = sys.argv[1] if len(sys.argv) > 1 else '192.168.1.0/24'
    scan_network(target)
```

## Execution Instructions

Run the script directly from your terminal by passing your target CIDR notation:

```bash
python3 subnet_scanner.py 192.168.10.0/24
```