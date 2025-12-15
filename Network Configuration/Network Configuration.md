# Network Configuration

Network architecture and configuration guide for our internal infrastructure. Our setup uses subnets for traffic isolation managed by OPNsense.

## Network Architecture

### Overview

Our network is designed with subnet-based isolation instead of VLANs. OPNsense manages traffic flow between subnets. Reverse proxies and tunnels handle cross-network service access.

### Network Segments

#### [[172.x Local Network]]  (Home/Internal)
- **Purpose**: Primary workstation network
- **Range**: 172.x.x.x
- **Devices**: Home network devices, workstations, internal services
- **Access**: Access to admin interfaces (Proxmox, Ubuntu servers)
- **SSH**: SSH through Cloudflare tunnel (no raw SSH exposure)
- **Proxmox Servers**: Configured with option to use 172 network

#### [[10.x VM Network]](Servers)
- **Purpose**: Isolated server network
- **Range**: 10.x.x.x
- **Devices**: Proxmox servers, VMs, containers, backend services
- **Traffic**: No direct inbound internet traffic
- **Exposure**: All exposures flow through Cloudflare Tunnel
- **Proxmox Servers**: Configured with option to use 10 network

#### [[IoT Segmentation]] (172.x - Restricted)
- **Purpose**: IoT devices intentionally kept separate
- **Network**: Part of 172 network but isolated via OPNsense rules
- **Restrictions**: 
  - No lateral movement into server networks
  - Can ONLY talk internally with specific guidance
  - Only outbound internet access permitted (highly restricted)
- **Management**: Traffic flow controlled via OPNsense firewall rules

## [[OPNSense Management]] and Configuration

OPNsense is used for internal IP and router management.

### Current Configuration Status
Both networks (172 and 10) are minimally configured and will eventually need to be built out more to secure the network.

### Traffic Isolation Strategy
- **Avoid VLANs**: Minimal reliance on VLANs; use dedicated "function-based" networks
- **Subnet-Based Model**: Use of dedicated "function-based" networks for logical separation
- **OPNsense Management**: OPNsense manages traffic flow between subnets
- **Firewall Rules**: Structured around subnets, not VLANs
- **Cloudflare Tunnel**: Prevents need for any port forwarding

### OPNsense Monitoring
- **IDS/IPS**: Monitoring via built-in IDS/IPS capabilities
- **Planning**: VPN eventually planned for administration
- **Approach**: Avoids unnecessary complexity at early stages

### IoT Network Isolation
The internal 172 network includes IoT items that are restricted:
- IoT devices can ONLY communicate internally
- Specific communication paths defined via OPNsense rules
- No external access from IoT network (or highly restricted)

## Proxmox Network Configuration
Proxmox servers are configured with options for both networks:
- **172 Network**: Available for home/internal use
- **10 Network**: Available for server infrastructure

### Network Selection
When creating VMs or containers in Proxmox:
- Choose appropriate network based on use case
- 172 network for internal/home devices
- 10 network for server infrastructure

## Backlog Items

### Network Security
- [ ] Complete network security audit and hardening
- [ ] Better documentation of firewall rules
- [ ] Automated config backups for OPNsense
- [ ] More granular application-layer isolation
- [ ] Intrusion detection/prevention setup

### Network Documentation
- [ ] Detailed network topology diagram
- [ ] Hardware diagram for lifecycle documentation
- [ ] IP address allocation documentation
- [ ] Subnet CIDR notation documentation
- [ ] OPNsense configuration backup procedures
- [ ] Backup/restore process for OPNsense

### Advanced Configuration
- [ ] DNS configuration and management
- [ ] DHCP configuration (if applicable)
- [ ] VPN setup for remote access (planned)
- [ ] Cross-network monitoring
- [ ] Network monitoring and alerting
- [ ] Traffic shaping and QoS rules
- [ ] Network performance optimization
- [ ] ISP failover installation

### IoT Network
- [ ] Complete IoT device inventory
- [ ] IoT network communication matrix
- [ ] IoT device security assessment
- [ ] Automated IoT device management

## Troubleshooting

### Common Issues

**Issue**: Device cannot reach specific subnet
- **Check**: OPNsense firewall rules
- **Verify**: Network configuration in Proxmox
- **Review**: Routing tables

**Issue**: IoT device cannot communicate as expected
- **Check**: OPNsense firewall rules for IoT network
- **Verify**: Device is on correct subnet
- **Review**: Communication matrix for allowed paths

### Network Testing

Basic connectivity testing:

```bash
# Test connectivity to another subnet
ping <target-ip>

# Check routing
ip route show

# Check firewall rules (if SSH access to OPNsense)
# Review firewall rules in OPNsense web interface
```

## Best Practices

1. **Subnet Isolation**: Use subnets for logical separation, not VLANs
2. **OPNsense Management**: All routing and firewall rules managed through OPNsense
3. **Minimal Access**: Follow principle of least privilege for network access
4. **Documentation**: Keep network configuration well-documented
5. **Security First**: Build out network security as priority when expanding

## Related Documentation

- [Server Setup](/guides/server-setup/) - Server network configuration
- [Creating Websites](/guides/creating-websites/) - Network considerations for web deployments
