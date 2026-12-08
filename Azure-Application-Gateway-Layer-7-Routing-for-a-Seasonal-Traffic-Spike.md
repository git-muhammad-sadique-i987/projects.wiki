> [!NOTE]
> **Lab build.** The scenario and company name come from a guided lab environment. The implementation, the screenshots and the write-up are mine.

### **The Challenge: Handling Seasonal Traffic Spikes**  
The lab scenario is The Root, an online plant retailer whose site buckles during peak sales such as Mother’s Day. Two web servers (`vm1` and `vm2`) need intelligent traffic routing to absorb the surge. The build replaces manual load balancing with **Azure Application Gateway**.

<img width="652" alt="S13-HOL Implement an Azure Application Gateway" src="https://github.com/user-attachments/assets/9115a4a8-8ac4-4ae8-83cf-62c71c6ae031" />

---

### **Why Application Gateway?**  
1. **Layer 7 Routing**: Distribute traffic based on URLs, hostnames, or paths.  
2. **Zero Downtime Updates**: Swap routing rules without disrupting users.  
3. **Cost Efficiency**: Pay only for consumed capacity (Standard v2 tier).  

---

### **Implementation: 3 Routing Strategies in 1 Gateway**  

#### **1. Basic Round-Robin Setup**  
*Evenly distribute traffic across servers.*  
**Steps**:  
1. **Create Gateway**:  
   - Name: `acg-app-gw`  
   - Tier: **Standard V2** (cost-optimized)  
   - Subnet: Dedicated `appgateway-subnet`  
   - Frontend IP: New public IP (`acg-app-gw-pip`)  

2. **Configure Backend Pool**:  
   - Pool: `vmbepool`  
   - Targets: `vm1` + `vm2`  

3. **Routing Rule**:  
   - Listener: `basiclistener` (HTTP:80)  
   - Backend Settings: `basichttpsettings` (HTTP:80)  

📸 *Screenshot* : Gateway’s "Backend pools" tab with both VMs.  
<img width="596" alt="VMBEPool" src="https://github.com/user-attachments/assets/998c9997-424d-44ce-83f9-16f8ddecf382" />

**Testing**:  
- Access the gateway’s public IP → Traffic alternates between `vm1`/`vm2` on refresh.  

---

#### **2. Multi-Site Hosting**  
*Route traffic by hostname (e.g., `vm1.theroot.com`).*  
**Steps**:  
1. **Create Dedicated Pools**:  
   - `vm1bepool` (only `vm1`)  
   - `vm2bepool` (only `vm2`)  

2. **Add Listeners**:  
   - `vm1listener`: Port **8080**, Host `vm1.theroot.com`  
   - `vm2listener`: Port **8081**, Host `vm2.theroot.com`  

3. **Link Rules**:  
   - `vm1multirouterule`: Routes `vm1.theroot.com:8080` → `vm1bepool`  
   - `vm2multirouterule`: Routes `vm2.theroot.com:8081` → `vm2bepool`  

**Testing**:  
1. On `user-vm`, edit `C:\Windows\System32\drivers\etc\hosts`:  
   ```  
   <Gateway_IP>    vm1.theroot.com  
   <Gateway_IP>    vm2.theroot.com  
   ```  
2. Access:  
   - `http://vm1.theroot.com:8080` → Always `vm1`  
   - `http://vm2.theroot.com:8081` → Always `vm2`  

📸 *Screenshot*: Show the hosts file and browser results for both URLs.  
<img width="960" alt="hostfile" src="https://github.com/user-attachments/assets/2128f35d-9dcf-4fc2-8e9f-928c0f2cab27" />
<img width="960" alt="Hostnameaccess" src="https://github.com/user-attachments/assets/8a597a2d-5343-4f8e-9696-0a04ca27e325" />

---

#### **3. URL Path-Based Routing**  
*Send `/images/` requests to `vm2`.*  
**Steps**:  
1. **Delete Old Rule**: Remove `basicroutingrule`.  
2. **Create Path Rule**:  
   - Rule: `urlrouterule`  
   - Listener: `basiclistener` (HTTP:80)  
   - Default target: `vm1bepool`  
   - Path `/images/*`: Route to `vm2bepool`  

**Testing**:  
- `http://<Gateway_IP>` → `vm1`  
- `http://<Gateway_IP>/images/` → `vm2`  
<img width="952" alt="PathBasedRouting-1" src="https://github.com/user-attachments/assets/ab40164d-9b2a-413c-8dd7-972194d4aec3" />
<img width="959" alt="PathBasedRouting-2" src="https://github.com/user-attachments/assets/ab9e03af-9de9-4a53-b9b4-156725fdf0c1" />

---

### **What the Build Demonstrates**  
- **Round-robin balancing** across `vm1` and `vm2` behind one public IP.  
- **Multi-site hosting** that routes by hostname on dedicated listeners.  
- **Path-based routing** that sends `/images/` to its own backend pool.  
- **One gateway** carrying all three routing strategies.

---

### **Lessons Learned**  
- **Isolate Subnets**: Always use dedicated subnets for gateways (security + performance).  
- **Start with V2 Tier**: Autoscaling handles traffic spikes effortlessly.  
- **Test with Hosts File**: Simulate DNS changes before go-live.  