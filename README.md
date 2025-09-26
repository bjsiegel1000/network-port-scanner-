# network-port-scanner-
# simple_port_scanner.py
# Author: Ben Siegel
# A lightweight Python-based port scanner for educational use

import socket
import sys
from datetime import datetime

def scan_target(host, ports):
    print(f"\nStarting scan on host: {host}\n")
    start_time = datetime.now()

    for port in ports:
        try:
            sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
            socket.setdefaulttimeout(0.5)
            result = sock.connect_ex((host, port))
            if result == 0:
                print(f"[+] Port {port}: OPEN")
            sock.close()
        except KeyboardInterrupt:
            print("\nExiting program.")
            sys.exit()
        except socket.gaierror:
            print("Hostname could not be resolved.")
            sys.exit()
        except socket.error:
            print("Couldn't connect to server.")
            sys.exit()

    end_time = datetime.now()
    total = end_time - start_time
    print(f"\nScan completed in: {total}")

if __name__ == "__main__":
    if len(sys.argv) != 2:
        print("Usage: python simple_port_scanner.py <target-host>")
        sys.exit()

    target_host = sys.argv[1]

    # Common ports to check (you can add more if you want)
    common_ports = [21, 22, 23, 25, 53, 80, 110, 135, 139, 143, 443, 445, 3389]

    scan_target(target_host, common_ports)
