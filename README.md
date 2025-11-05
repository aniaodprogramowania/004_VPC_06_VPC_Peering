# Google Cloud VPC - VPC Peering

## Step-01: Introduction
In this guide, we will learn:
- Create two VPCs: vpc1 and vpc2
- Create two subnets, one in each VPC (vpc1subnet, vpc2subnet)
- Create two VM instances, one in each subnet (vpc1-vm, vpc2-vm)
- Verify ping tests from VM Instances - should **FAIL** initially
- Create VPC Peering connections between VPC1 and VPC2
- Verify ping tests from VM instances after peering - should **PASS**

**Why are we doing this?**  
VPC Peering allows different VPCs to communicate privately using internal IP addresses. This is essential for:
- **Network isolation with connectivity**: Keep different environments (dev, staging, prod) separate but able to communicate when needed
- **Multi-project architectures**: Connect VPCs across different GCP projects
- **Shared services**: Allow multiple VPCs to access centralized services (monitoring, logging, databases)
- **Performance**: Traffic stays on Google's private network, reducing latency and improving security
- **Cost efficiency**: No need for external IPs or VPN gateways for inter-VPC communication

By default, VPCs are completely isolated. VPC Peering creates a direct connection between them.

---

## Step-02: Create VPC1 and Subnet in VPC1

### Step-02-01: Create VPC1

**What we do:**

**Option 1: Using Web Console**
- Go to VPC Network → **CREATE VPC NETWORK**
- **Name:** vpc1
- **Description:** VPC1 custom mode
- **Subnets:** Custom
- **Firewall rules:**
  - allow-ssh
  - allow-icmp
  - allow-custom
- **Dynamic routing mode:** Global (Leave to default)
- Click on **CREATE**

**Option 2: Using CLI**
```bash
# Set Project 
gcloud config set project ania-levelup

# Create VPC1 in custom mode
gcloud compute networks create vpc1 \
    --subnet-mode=custom \
    --description="VPC1 custom mode" \
    --bgp-routing-mode=global

# Create firewall rule to allow SSH
gcloud compute firewall-rules create vpc1-allow-ssh \
    --network=vpc1 \
    --allow=tcp:22 \
    --source-ranges=0.0.0.0/0 \
    --description="Allow SSH from anywhere"

# Create firewall rule to allow ICMP (ping)
gcloud compute firewall-rules create vpc1-allow-icmp \
    --network=vpc1 \
    --allow=icmp \
    --source-ranges=0.0.0.0/0 \
    --description="Allow ICMP from anywhere"

# Create firewall rule to allow internal traffic
gcloud compute firewall-rules create vpc1-allow-custom \
    --network=vpc1 \
    --allow=tcp:0-65535,udp:0-65535,icmp \
    --source-ranges=10.0.0.0/8 \
    --description="Allow internal traffic between subnets"

# Verify VPC creation
gcloud compute networks list
gcloud compute networks describe vpc1
```

**Why are we doing this?**  
We create the first VPC with custom mode to have full control over subnet creation. The firewall rules allow:
- **SSH**: Remote access to VMs
- **ICMP**: Ping testing for connectivity verification
- **Custom/Internal**: Communication between resources within the VPC (source range 10.0.0.0/8 covers common private IP ranges)

### Step-02-02: Create a Subnet in VPC1

**What we do:**

**Option 1: Using Web Console**
- Go to VPC Networks → vpc1 → SUBNETS → ADD SUBNET
- **Name:** vpc1subnet
- **Description:** vpc1subnet in us-central1 region
- **VPC Network:** vpc1
- **Region:** us-central1
- **Purpose:** None
- **IP stack type:** IPv4 (single-stack)
- **IP Subnet:** 10.1.0.0/16
- REST ALL LEAVE TO DEFAULT
- Click on **ADD**

**Option 2: Using CLI**
```bash
# Create subnet in vpc1
gcloud compute networks subnets create vpc1subnet \
    --network=vpc1 \
    --region=us-central1 \
    --range=10.1.0.0/16 \
    --description="vpc1subnet in us-central1 region"

# Verify subnet creation
gcloud compute networks subnets list --network=vpc1
gcloud compute networks subnets describe vpc1subnet --region=us-central1
```

**Why are we doing this?**  
The subnet 10.1.0.0/16 provides 65,536 IP addresses in the us-central1 region. This is the network segment where vpc1-vm will be deployed. Using a /16 subnet gives us plenty of IP addresses for growth while keeping the address space organized.

---

## Step-03: Create VPC2 and Subnet in VPC2

### Step-03-01: Create VPC2

**What we do:**

**Option 1: Using Web Console**
- Go to VPC Network → **CREATE VPC NETWORK**
- **Name:** vpc2
- **Description:** VPC2 custom mode
- **Subnets:** Custom
- **Firewall rules:**
  - allow-ssh
  - allow-icmp
  - allow-custom
- **Dynamic routing mode:** Global (Leave to default)
- Click on **CREATE**

**Option 2: Using CLI**
```bash
# Create VPC2 in custom mode
gcloud compute networks create vpc2 \
    --subnet-mode=custom \
    --description="VPC2 custom mode" \
    --bgp-routing-mode=global

# Create firewall rule to allow SSH
gcloud compute firewall-rules create vpc2-allow-ssh \
    --network=vpc2 \
    --allow=tcp:22 \
    --source-ranges=0.0.0.0/0 \
    --description="Allow SSH from anywhere"

# Create firewall rule to allow ICMP (ping)
gcloud compute firewall-rules create vpc2-allow-icmp \
    --network=vpc2 \
    --allow=icmp \
    --source-ranges=0.0.0.0/0 \
    --description="Allow ICMP from anywhere"

# Create firewall rule to allow internal traffic
gcloud compute firewall-rules create vpc2-allow-custom \
    --network=vpc2 \
    --allow=tcp:0-65535,udp:0-65535,icmp \
    --source-ranges=10.0.0.0/8 \
    --description="Allow internal traffic between subnets"

# Verify VPC creation
gcloud compute networks list
gcloud compute networks describe vpc2
```

**Why are we doing this?**  
We create a second, completely isolated VPC with the same firewall rules as vpc1. This simulates a realistic scenario where you might have:
- Separate environments (development vs production)
- Different projects or teams
- Isolated security domains

Even though both VPCs exist in the same project, they cannot communicate until we establish VPC Peering.

### Step-03-02: Create a Subnet in VPC2

**What we do:**

**Option 1: Using Web Console**
- Go to VPC Networks → vpc2 → SUBNETS → ADD SUBNET
- **Name:** vpc2subnet
- **Description:** vpc2subnet in us-central1 region
- **VPC Network:** vpc2
- **Region:** us-central1
- **Purpose:** None
- **IP stack type:** IPv4 (single-stack)
- **IP Subnet:** 10.8.0.0/16
- REST ALL LEAVE TO DEFAULT
- Click on **ADD**

**Option 2: Using CLI**
```bash
# Create subnet in vpc2
gcloud compute networks subnets create vpc2subnet \
    --network=vpc2 \
    --region=us-central1 \
    --range=10.8.0.0/16 \
    --description="vpc2subnet in us-central1 region"

# Verify subnet creation
gcloud compute networks subnets list --network=vpc2
gcloud compute networks subnets describe vpc2subnet --region=us-central1
```

**Why are we doing this?**  
The subnet 10.8.0.0/16 in vpc2 is intentionally different from vpc1's 10.1.0.0/16. This demonstrates:
- **Non-overlapping IP ranges**: VPC Peering requires that subnet ranges don't overlap
- **Independent addressing**: Each VPC can use its own IP address scheme
- **Clear separation**: Makes it easy to identify which VPC a VM belongs to based on its IP

**Critical concept**: VPC Peering will NOT work if the subnet ranges overlap (e.g., both using 10.1.0.0/16).

---

## Step-04: Create VM Instances in Both VPCs

**What we do:**
```bash
# Set Project 
gcloud config set project ania-levelup

# Create VM in vpc1subnet
gcloud compute instances create vpc1-vm \
    --zone=us-central1-a \
    --machine-type=e2-micro \
    --network-interface=subnet=vpc1subnet

# Create VM in vpc2subnet
gcloud compute instances create vpc2-vm \
    --zone=us-central1-a \
    --machine-type=e2-micro \
    --network-interface=subnet=vpc2subnet

# List all VM instances
gcloud compute instances list

# Get internal IP addresses
echo "VPC1-VM Internal IP:"
gcloud compute instances describe vpc1-vm \
    --zone=us-central1-a \
    --format='get(networkInterfaces[0].networkIP)'

echo "VPC2-VM Internal IP:"
gcloud compute instances describe vpc2-vm \
    --zone=us-central1-a \
    --format='get(networkInterfaces[0].networkIP)'
```

**Why are we doing this?**  
We create one VM in each VPC to test connectivity:
- **vpc1-vm**: Lives in vpc1subnet (10.1.0.0/16 range)
- **vpc2-vm**: Lives in vpc2subnet (10.8.0.0/16 range)

These VMs will be used to verify:
1. **Before peering**: They cannot communicate (isolation)
2. **After peering**: They can communicate (connectivity)

This demonstrates the fundamental concept of VPC isolation and how peering changes that.

---

## Step-05: Verify Ping Test Between Both VMs (Before Peering)

**What we do:**
```bash
# Get internal IPs first (save these for testing)
VPC1_INTERNAL_IP=$(gcloud compute instances describe vpc1-vm \
    --zone=us-central1-a \
    --format='get(networkInterfaces[0].networkIP)')

VPC2_INTERNAL_IP=$(gcloud compute instances describe vpc2-vm \
    --zone=us-central1-a \
    --format='get(networkInterfaces[0].networkIP)')

echo "VPC1-VM Internal IP: $VPC1_INTERNAL_IP"
echo "VPC2-VM Internal IP: $VPC2_INTERNAL_IP"

# Test 1: Connect to vpc1-vm and ping vpc2-vm
gcloud compute ssh --zone "us-central1-a" "vpc1-vm" --project "ania-levelup"

# Once connected to vpc1-vm, run:
ping <vpc2-vm-internal-ip>
# Example: ping 10.8.0.2
# Press Ctrl+C to stop after a few attempts

# Exit from vpc1-vm
exit

# Test 2: Connect to vpc2-vm and ping vpc1-vm
gcloud compute ssh --zone "us-central1-a" "vpc2-vm" --project "ania-levelup"

# Once connected to vpc2-vm, run:
ping <vpc1-vm-internal-ip>
# Example: ping 10.1.0.2
# Press Ctrl+C to stop after a few attempts

# Exit from vpc2-vm
exit
```

**Expected Observation:**
- ❌ Ping test from vpc1-vm to vpc2-vm should **FAIL**
- ❌ Ping test from vpc2-vm to vpc1-vm should **FAIL**

**Example of failed ping:**
```bash
$ ping 10.8.0.2
PING 10.8.0.2 (10.8.0.2) 56(84) bytes of data.
^C
--- 10.8.0.2 ping statistics ---
10 packets transmitted, 0 received, 100% packet loss, time 9215ms
```

**Why are we doing this?**  
This test proves that VPCs are **completely isolated by default**:
- Even though both VMs are in the same GCP project
- Even though both VMs are in the same region (us-central1)
- Even though we have firewall rules allowing ICMP
- The VMs cannot communicate because they're in different VPC networks

This isolation is a fundamental security feature of GCP networking. VPC Peering is the solution that allows controlled connectivity between isolated VPCs.

---

## Step-06: Create VPC Peering Connections for VPC1 and VPC2

### Step-06-01: Create VPC Peering Connection from VPC1 to VPC2

**What we do:**

**Option 1: Using Web Console**
- Go to VPC Network → VPC network peering → **CREATE PEERING CONNECTION**
- **Name:** vpc1-to-vpc2-peering
- **Your VPC Network:** vpc1
- **Peered VPC network:** In project ania-levelup
- **VPC network name:** vpc2
- **IPv4 (single-stack):** Enabled
- **Import subnet routes with privately used public IPv4 addresses:** ENABLED
- **Export subnet routes with privately used public IPv4 addresses:** ENABLED
- Click on **CREATE**

**Option 2: Using CLI**
```bash
# Create VPC peering from vpc1 to vpc2
gcloud compute networks peerings create vpc1-to-vpc2-peering \
    --network=vpc1 \
    --peer-project=ania-levelup \
    --peer-network=vpc2 \
    --import-custom-routes \
    --export-custom-routes

# Check peering status (will show as INACTIVE until both sides are created)
gcloud compute networks peerings list --network=vpc1
```

**Why are we doing this?**  
This creates the first half of the VPC Peering connection. Key concepts:
- **Bidirectional setup required**: VPC Peering requires configuration from BOTH sides
- **Your VPC**: vpc1 (the VPC we're configuring peering for)
- **Peer VPC**: vpc2 (the VPC we want to connect to)
- **Import/Export routes**: Allows route exchange between VPCs

At this point, the peering status will be **INACTIVE** because we've only configured one side.

### Step-06-02: Create VPC Peering Connection from VPC2 to VPC1

**What we do:**

**Option 1: Using Web Console**
- Go to VPC Network → VPC network peering → **CREATE PEERING CONNECTION**
- **Name:** vpc2-to-vpc1-peering
- **Your VPC Network:** vpc2
- **Peered VPC network:** In project ania-levelup
- **VPC network name:** vpc1
- **IPv4 (single-stack):** Enabled
- **Import subnet routes with privately used public IPv4 addresses:** ENABLED
- **Export subnet routes with privately used public IPv4 addresses:** ENABLED
- Click on **CREATE**

**Option 2: Using CLI**
```bash
# Create VPC peering from vpc2 to vpc1
gcloud compute networks peerings create vpc2-to-vpc1-peering \
    --network=vpc2 \
    --peer-project=ania-levelup \
    --peer-network=vpc1 \
    --import-custom-routes \
    --export-custom-routes

# Check peering status (should now show as ACTIVE)
gcloud compute networks peerings list --network=vpc2
```

**Why are we doing this?**  
This creates the second half of the VPC Peering connection:
- **Completes the bidirectional setup**: Both VPCs now know about each other
- **Activates the peering**: Status changes from INACTIVE to ACTIVE
- **Enables communication**: Routes are now exchanged and traffic can flow

**Important**: VPC Peering is NOT like a simple network cable - it requires explicit configuration from both sides. This provides:
- Security: Both network owners must agree to the peering
- Control: Either side can terminate the peering independently
- Audit: Clear visibility into which VPCs are connected

---

## Step-07: Verify VPC Peering Connection Status

**What we do:**

**Option 1: Using Web Console**
- Go to VPC Network → VPC network peering
- Verify both peering connections show status as **ACTIVE**

**Option 2: Using CLI**
```bash
# List all VPC peering connections
gcloud compute networks peerings list

# Check vpc1 peering details
gcloud compute networks peerings list --network=vpc1

# Check vpc2 peering details
gcloud compute networks peerings list --network=vpc2

# Detailed view of specific peering
gcloud compute networks peerings describe vpc1-to-vpc2-peering \
    --network=vpc1

gcloud compute networks peerings describe vpc2-to-vpc1-peering \
    --network=vpc2
```

**Expected Output:**
```
NAME                     NETWORK  PEER_PROJECT      PEER_NETWORK  STATE   STATE_DETAILS
vpc1-to-vpc2-peering     vpc1     ania-levelup      vpc2          ACTIVE  [OK]
vpc2-to-vpc1-peering     vpc2     ania-levelup      vpc1          ACTIVE  [OK]
```

**Why are we doing this?**  
Verification is crucial because:
- **ACTIVE status**: Confirms both sides of the peering are properly configured
- **Route exchange**: Ensures subnet routes are being shared between VPCs
- **Troubleshooting**: If status is not ACTIVE, it indicates a configuration problem

**Possible statuses:**
- **ACTIVE**: Peering is working correctly ✅
- **INACTIVE**: Only one side configured, waiting for the other side
- **ERROR**: Configuration problem (e.g., overlapping IP ranges)

---

## Step-08: Verify Ping Test Between Both VMs (After Peering)

**What we do:**
```bash
# Get internal IPs (if not already saved)
VPC1_INTERNAL_IP=$(gcloud compute instances describe vpc1-vm \
    --zone=us-central1-a \
    --format='get(networkInterfaces[0].networkIP)')

VPC2_INTERNAL_IP=$(gcloud compute instances describe vpc2-vm \
    --zone=us-central1-a \
    --format='get(networkInterfaces[0].networkIP)')

echo "VPC1-VM Internal IP: $VPC1_INTERNAL_IP"
echo "VPC2-VM Internal IP: $VPC2_INTERNAL_IP"

# Test 1: Connect to vpc1-vm and ping vpc2-vm
gcloud compute ssh --zone "us-central1-a" "vpc1-vm" --project "ania-levelup"

# Once connected to vpc1-vm, run:
ping <vpc2-vm-internal-ip>
# Example: ping 10.8.0.2
# You should see successful responses!

# Test DNS resolution (optional)
ping -c 4 10.8.0.2

# Exit from vpc1-vm
exit

# Test 2: Connect to vpc2-vm and ping vpc1-vm
gcloud compute ssh --zone "us-central1-a" "vpc2-vm" --project "ania-levelup"

# Once connected to vpc2-vm, run:
ping <vpc1-vm-internal-ip>
# Example: ping 10.1.0.2
# You should see successful responses!

# Test DNS resolution (optional)
ping -c 4 10.1.0.2

# Exit from vpc2-vm
exit
```

**Expected Observation:**
- ✅ Ping test from vpc1-vm to vpc2-vm should **PASS**
- ✅ Ping test from vpc2-vm to vpc1-vm should **PASS**

**Example of successful ping:**
```bash
$ ping 10.8.0.2
PING 10.8.0.2 (10.8.0.2) 56(84) bytes of data.
64 bytes from 10.8.0.2: icmp_seq=1 ttl=64 time=1.23 ms
64 bytes from 10.8.0.2: icmp_seq=2 ttl=64 time=0.456 ms
64 bytes from 10.8.0.2: icmp_seq=3 ttl=64 time=0.432 ms
64 bytes from 10.8.0.2: icmp_seq=4 ttl=64 time=0.401 ms
^C
--- 10.8.0.2 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3067ms
rtt min/avg/max/mdev = 0.401/0.629/1.230/0.354 ms
```

**Why are we doing this?**  
This test proves that VPC Peering is working:
- **Private connectivity**: VMs communicate using internal IPs (no internet involved)
- **Low latency**: Traffic stays on Google's private network
- **Bidirectional**: Both directions work (vpc1→vpc2 and vpc2→vpc1)
- **Secure**: No external IPs needed, traffic never leaves Google's network

This is the key benefit of VPC Peering - isolated VPCs can now communicate securely and efficiently.

---

## Step-09: Clean Up Resources

**What we do:**
```bash
# Delete VM instances
gcloud compute instances delete vpc1-vm --zone=us-central1-a --quiet
gcloud compute instances delete vpc2-vm --zone=us-central1-a --quiet

# Delete VPC peering connections (must be done before deleting VPCs)
gcloud compute networks peerings delete vpc1-to-vpc2-peering \
    --network=vpc1 \
    --quiet

gcloud compute networks peerings delete vpc2-to-vpc1-peering \
    --network=vpc2 \
    --quiet

# Delete subnets
gcloud compute networks subnets delete vpc1subnet --region=us-central1 --quiet
gcloud compute networks subnets delete vpc2subnet --region=us-central1 --quiet

# Delete firewall rules for vpc1
gcloud compute firewall-rules delete vpc1-allow-ssh --quiet
gcloud compute firewall-rules delete vpc1-allow-icmp --quiet
gcloud compute firewall-rules delete vpc1-allow-custom --quiet

# Delete firewall rules for vpc2
gcloud compute firewall-rules delete vpc2-allow-ssh --quiet
gcloud compute firewall-rules delete vpc2-allow-icmp --quiet
gcloud compute firewall-rules delete vpc2-allow-custom --quiet

# Delete VPC networks
gcloud compute networks delete vpc1 --quiet
gcloud compute networks delete vpc2 --quiet

# Verify cleanup
gcloud compute instances list
gcloud compute networks peerings list
gcloud compute networks list
gcloud compute firewall-rules list
```

**Why are we doing this?**  
Proper cleanup is essential:
- **Order matters**: Peering must be deleted before VPCs, subnets before networks
- **Cost avoidance**: VMs and persistent disks cost money while they exist
- **Clean environment**: Prevents confusion and resource conflicts in future work

---

## Summary

In this tutorial, you learned:
- **VPC Isolation**: By default, VPCs cannot communicate with each other
- **VPC Peering**: Enables private connectivity between isolated VPCs
- **Bidirectional Configuration**: Both sides must create peering connections
- **Non-overlapping IP Ranges**: Critical requirement for successful peering
- **Private Connectivity**: Traffic uses internal IPs and stays on Google's network

**Key Concepts:**

| Aspect | Before Peering | After Peering |
|--------|----------------|---------------|
| **Connectivity** | Completely isolated | Private connectivity enabled |
| **Routing** | No routes between VPCs | Routes automatically exchanged |
| **Traffic Path** | N/A (blocked) | Google's private network |
| **Latency** | N/A | Low (internal network) |
| **Security** | Maximum isolation | Controlled connectivity |
| **Cost** | No inter-VPC charges | No additional charges for peering |

**VPC Peering Requirements:**

✅ **Must Have:**
1. Non-overlapping subnet IP ranges
2. Peering configured from both sides
3. Appropriate firewall rules (allow-custom/allow-icmp)
4. Both VPCs in ACTIVE state

❌ **Cannot Have:**
1. Overlapping subnet IP ranges
2. Transitive peering (if vpc1↔vpc2 and vpc2↔vpc3, vpc1 cannot reach vpc3)
3. Circular dependencies

**VPC Peering vs Other Connectivity Options:**

| Method | Use Case | Complexity | Cost | Latency |
|--------|----------|------------|------|---------|
| **VPC Peering** | Same organization, GCP-to-GCP | Low | None | Lowest |
| **Cloud VPN** | On-premises to GCP, encrypted | Medium | VPN gateway charges | Higher |
| **Cloud Interconnect** | High bandwidth on-premises | High | Dedicated circuit costs | Low |
| **Shared VPC** | Single VPC, multiple projects | Medium | None | Lowest |

**Best Practices:**

1. **Plan IP address ranges carefully**:
   - Use non-overlapping CIDR blocks from the start
   - Document your IP addressing scheme
   - Reserve address space for future growth

2. **Use descriptive naming**:
   - Name peering connections clearly (e.g., `vpc1-to-vpc2-peering`)
   - Include direction and purpose in names
   - Maintain consistent naming conventions

3. **Implement proper firewall rules**:
   - Don't just allow all traffic - be specific
   - Use network tags for granular control
   - Regularly audit firewall rules

4. **Monitor and log**:
   - Enable VPC Flow Logs
   - Monitor peering connection health
   - Set up alerts for peering state changes

5. **Consider alternatives**:
   - **Shared VPC**: If all projects are in same organization
   - **Cloud VPN**: If encryption is required
   - **Private Service Connect**: For managed services

**Common Use Cases:**

1. **Multi-environment architecture**:
   ```
   Production VPC ←→ Shared Services VPC
   Development VPC ←→ Shared Services VPC
   ```

2. **Hub-and-spoke model**:
   ```
   Spoke1 VPC ←→ Hub VPC ←→ Spoke2 VPC
   (Note: Spoke1 and Spoke2 cannot communicate directly)
   ```

3. **Multi-project setup**:
   ```
   Project A VPC ←→ Project B VPC
   (Requires proper IAM permissions)
   ```

**Limitations to Remember:**

1. **No transitive peering**: If A↔B and B↔C, then A cannot reach C
2. **Subnet limit**: Each VPC can peer with up to 25 other VPCs
3. **No overlapping subnets**: Peering fails if IP ranges overlap
4. **No route aggregation**: Each subnet route is exchanged individually
5. **Cross-project requires IAM**: Need `compute.networkAdmin` role

**Troubleshooting Common Issues:**

**Issue**: Peering shows INACTIVE
- **Solution**: Ensure both sides are configured; check for typos in network names

**Issue**: Ping fails after peering is ACTIVE
- **Solution**: Check firewall rules; ensure allow-icmp and allow-custom rules exist

**Issue**: Cannot create peering - IP range overlap
- **Solution**: Redesign one VPC's subnet ranges to avoid overlap

**Issue**: Can reach some subnets but not others
- **Solution**: Verify all subnet routes are being exported/imported

**Key Takeaway:** VPC Peering is the simplest and most cost-effective way to connect GCP VPCs within the same organization. It provides secure, low-latency, private connectivity without the complexity of VPNs or additional infrastructure. However, careful planning of IP address ranges and understanding the limitations (especially no transitive peering) are essential for success.
