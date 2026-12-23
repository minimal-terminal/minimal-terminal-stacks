# Docker Container Auto-Healer

A lightweight Python script leveraging the official Docker SDK to inspect container health states and automatically recover failed or unhealthy services across your homelab infrastructure.

## Prerequisites

- Python 3.8+
- Docker daemon socket access
- Python Docker SDK (`pip install docker`)

## Complete Python Script

```python
import docker

def heal_containers():
    client = docker.from_env()
    print('[+] Scanning active Docker containers...')
    
    for container in client.containers.list(all=True):
        state = container.attrs.get('State', {})
        health = state.get('Health', {}).get('Status')
        status = container.status
        
        if health == 'unhealthy':
            print(f'[!] Restarting unhealthy container: {container.name}')
            container.restart()
        elif status != 'running' and status != 'paused':
            print(f'[!] Starting stopped container: {container.name}')
            container.start()
            
    print('[+] Container fleet status healthy.')

if __name__ == '__main__':
    heal_containers()
```

## Automated Cron Execution

To run this script automatically every 5 minutes via cron:

```bash
*/5 * * * * /usr/bin/python3 /path/to/docker_healer.py >> /var/log/docker_healer.log 2>&1
```