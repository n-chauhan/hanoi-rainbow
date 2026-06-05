# Networking

## Table of Contents

- [VPC Networking](#vpc-networking)
- [Load Balancers](#load-balancers)
- [Cloud Internet Services](#cloud-internet-services)
- [Direct Link](#direct-link)
- [Transit Gateway](#transit-gateway)
- [VPN](#vpn)

---

## VPC Networking

## Subnets and Routing

```bash
# Create subnet
ibmcloud is subnet-create my-subnet my-vpc \
  --ipv4-cidr-block 10.240.1.0/24 \
  --zone us-south-1

# Create routing table
ibmcloud is vpc-routing-table-create my-vpc \
  --name custom-routes

# Add route
ibmcloud is vpc-routing-table-route-create my-vpc <RT-ID> \
  --zone us-south-1 \
  --destination 192.168.1.0/24 \
  --next-hop <GATEWAY-IP>
```

### Security Groups

```bash
# Create security group
ibmcloud is security-group-create web-sg my-vpc

# Add rules
ibmcloud is security-group-rule-add web-sg inbound tcp \
  --port-min 443 --port-max 443 --remote 0.0.0.0/0
```

### Network ACLs

```bash
# Create ACL
ibmcloud is network-acl-create my-acl my-vpc

# Add inbound rule
ibmcloud is network-acl-rule-add my-acl allow inbound all \
  0.0.0.0/0 443 443 --before <RULE-ID>
```

---

## Load Balancers

### Application Load Balancer

**Create ALB:**

```bash
# Create load balancer
ibmcloud is load-balancer-create my-alb public \
  --subnet <SUBNET-ID-1> \
  --subnet <SUBNET-ID-2> \
  --subnet <SUBNET-ID-3>

# Create backend pool
ibmcloud is load-balancer-pool-create my-pool my-alb \
  --algorithm round_robin \
  --protocol http \
  --health-delay 5 \
  --health-max-retries 2 \
  --health-timeout 2 \
  --health-type http \
  --health-monitor-url /health

# Add pool members
ibmcloud is load-balancer-pool-member-create my-alb my-pool \
  8080 <VSI-IP> --weight 50

# Create listener
ibmcloud is load-balancer-listener-create my-alb \
  443 https \
  --certificate-instance <CERT-CRN> \
  --default-pool my-pool
```

**Terraform:**

```hcl
resource "ibm_is_lb" "alb" {
  name    = "my-alb"
  subnets = [
    ibm_is_subnet.subnet_1.id,
    ibm_is_subnet.subnet_2.id,
    ibm_is_subnet.subnet_3.id
  ]
  type = "public"
}

resource "ibm_is_lb_pool" "pool" {
  lb                      = ibm_is_lb.alb.id
  name                    = "my-pool"
  protocol                = "http"
  algorithm               = "round_robin"
  health_delay            = 5
  health_retries          = 2
  health_timeout          = 2
  health_type             = "http"
  health_monitor_url      = "/health"
  health_monitor_port     = 8080
}

resource "ibm_is_lb_pool_member" "member" {
  lb             = ibm_is_lb.alb.id
  pool           = ibm_is_lb_pool.pool.id
  port           = 8080
  target_address = ibm_is_instance.vsi.primary_network_interface[0].primary_ipv4_address
  weight         = 50
}

resource "ibm_is_lb_listener" "listener" {
  lb                   = ibm_is_lb.alb.id
  port                 = 443
  protocol             = "https"
  certificate_instance = ibm_sm_certificate.cert.crn
  default_pool         = ibm_is_lb_pool.pool.id
}
```

### Network Load Balancer

```bash
# Create NLB
ibmcloud is load-balancer-create my-nlb public \
  --subnet <SUBNET-ID> \
  --profile network-fixed
```

---

## Cloud Internet Services

### DNS Management

```bash
# Create CIS instance
ibmcloud resource service-instance-create my-cis \
  internet-svcs standard global

# Add domain
ibmcloud cis domain-add <CIS-INSTANCE-ID> example.com

# Create DNS record
ibmcloud cis dns-record-create <CIS-INSTANCE-ID> <DOMAIN-ID> \
  --type A --name www --content 203.0.113.10 --proxied true
```

### CDN Configuration

```bash
# Enable CDN
ibmcloud cis cache-settings-update <CIS-INSTANCE-ID> <DOMAIN-ID> \
  --value aggressive
```

### DDoS Protection

Automatically enabled with Cloud Internet Services.

### Web Application Firewall

```bash
# Enable WAF
ibmcloud cis waf-package-set <CIS-INSTANCE-ID> <DOMAIN-ID> <PACKAGE-ID> \
  --mode on
```

---

## Direct Link

### Overview

Dedicated private connection between on-premises and IBM Cloud.

**Types:**

- **Direct Link Dedicated**: Single-tenant 1-10 Gbps
- **Direct Link Connect**: Multi-tenant via partners

### Create Direct Link

```bash
# Create Direct Link
ibmcloud dl gateway-create \
  --name my-direct-link \
  --type dedicated \
  --speed-mbps 1000 \
  --bgp-asn 65000 \
  --bgp-base-cidr 169.254.0.0/16 \
  --location <LOCATION>

# Create virtual connection to VPC
ibmcloud dl gateway-vc-create <GATEWAY-ID> \
  --name to-prod-vpc \
  --type vpc \
  --network-id <VPC-CRN>
```

---

## Transit Gateway

### Overview

Connect multiple VPCs and on-premises networks.

```bash
# Create transit gateway
ibmcloud tg gateway-create \
  --name my-tg \
  --location us-south \
  --routing global

# Connect VPC
ibmcloud tg connection-create <TG-ID> \
  --name vpc1-connection \
  --network-type vpc \
  --network-id <VPC-CRN>

# Connect Direct Link
ibmcloud tg connection-create <TG-ID> \
  --name dl-connection \
  --network-type directlink \
  --network-id <DL-CRN>
```

**Terraform:**

```hcl
resource "ibm_tg_gateway" "tg" {
  name     = "my-tg"
  location = "us-south"
  global   = true
}

resource "ibm_tg_connection" "vpc1" {
  gateway      = ibm_tg_gateway.tg.id
  network_type = "vpc"
  name         = "vpc1-connection"
  network_id   = ibm_is_vpc.vpc1.crn
}

resource "ibm_tg_connection" "vpc2" {
  gateway      = ibm_tg_gateway.tg.id
  network_type = "vpc"
  name         = "vpc2-connection"
  network_id   = ibm_is_vpc.vpc2.crn
}
```

---

## VPN

### Site-to-Site VPN

```bash
# Create VPN gateway
ibmcloud is vpn-gateway-create my-vpn-gateway \
  --subnet <SUBNET-ID>

# Create VPN connection
ibmcloud is vpn-gateway-connection-create my-connection my-vpn-gateway \
  --peer-address 203.0.113.5 \
  --psk mysecretkey \
  --local-cidr 10.240.0.0/16 \
  --peer-cidr 192.168.0.0/16
```

**Terraform:**

```hcl
resource "ibm_is_vpn_gateway" "vpn" {
  name   = "my-vpn-gateway"
  subnet = ibm_is_subnet.subnet.id
}

resource "ibm_is_vpn_gateway_connection" "connection" {
  name          = "my-connection"
  vpn_gateway   = ibm_is_vpn_gateway.vpn.id
  peer_address  = "203.0.113.5"
  preshared_key = "mysecretkey"
  local_cidrs   = ["10.240.0.0/16"]
  peer_cidrs    = ["192.168.0.0/16"]
}
```

### Client-to-Site VPN

```bash
# Create secret group for VPN certificates
ibmcloud secrets-manager secret-group-create \
  --name my-vpc-vpn-certs

# Create Root CA
ibmcloud secrets-manager configuration-create \
  --config-type private_cert_configuration_root_ca \
  --name my-vpc-root-ca \
  --certificate-common-name "VPN Root CA" \
  --private-cert-max-ttl 87600h

# Create Intermediate CA signed by Root CA
ibmcloud secrets-manager configuration-create \
  --config-type private_cert_configuration_intermediate_ca \
  --name my-vpc-intermediate-ca \
  --certificate-common-name "VPN Intermediate CA" \
  --private-cert-max-ttl 43800h \
  --private-cert-signing-method internal \
  --private-cert-issuer my-vpc-root-ca

# Sign Intermediate CA
ibmcloud secrets-manager configuration-action-create \
  --name my-vpc-root-ca \
  --config-type private_cert_configuration_root_ca \
  --config-action-action-type private_cert_configuration_action_sign_intermediate \
  --config-action-intermediate-certificate-authority my-vpc-intermediate-ca

# Create certificate template
ibmcloud secrets-manager configuration-create \
  --config-type private_cert_configuration_template \
  --name my-vpc-vpn-template \
  --private-cert-ca-name my-vpc-intermediate-ca \
  --private-cert-allow-any-name \
  --private-cert-server-flag \
  --private-cert-client-flag

# Issue VPN server certificate
ibmcloud secrets-manager secret-create \
  --secret-type private_cert \
  --secret-name my-vpc-vpn-server-cert \
  --private-cert-template-name my-vpc-vpn-template \
  --certificate-common-name "vpn.my-vpc.example.com" \
  --secret-ttl 8760h \
  --secret-group-id <SECRET-GROUP-ID>

# Authorize VPN server to read certificate from Secrets Manager
ibmcloud iam authorization-policy-create is secrets-manager SecretsReader \
  --source-resource-type vpn-server \
  --target-service-instance-id <SM-INSTANCE-ID>

# Create dedicated VPN subnet
ibmcloud is subnet-create my-vpc-vpn-subnet my-vpc \
  --ipv4-cidr-block 10.240.64.0/24 \
  --zone us-south-2

# Create VPN server with IAM username authentication
ibmcloud is vpn-server-create \
  --name my-vpc-vpn \
  --cert <VPN-CERT-CRN> \
  --client-auth-methods username \
  --client-ip-pool 172.21.0.0/22 \
  --subnet <SUBNET-ID> \
  --client-dns 161.26.0.10,161.26.0.11 \
  --port 443 \
  --protocol udp \
  --enable-split-tunnel true

# Add routes (VPC subnet, IBM CSE, IaaS)
ibmcloud is vpn-server-route-create <VPN-SERVER-ID> \
  --destination 10.240.0.0/16 --action deliver --name vpc-route
ibmcloud is vpn-server-route-create <VPN-SERVER-ID> \
  --destination 166.8.0.0/14 --action deliver --name cse-route
ibmcloud is vpn-server-route-create <VPN-SERVER-ID> \
  --destination 161.26.0.0/16 --action deliver --name iaas-route

# Open inbound ports on security group for VPN clients
ibmcloud is security-group-rule-add <SG-ID> inbound tcp \
  --port-min 22 --port-max 22 --remote 172.21.0.0/22
ibmcloud is security-group-rule-add <SG-ID> inbound tcp \
  --port-min 443 --port-max 443 --remote 172.21.0.0/22
ibmcloud is security-group-rule-add <SG-ID> inbound udp \
  --port-min 443 --port-max 443 --remote 0.0.0.0/0
ibmcloud is security-group-rule-add <SG-ID> inbound icmp \
  --remote 172.21.0.0/22

# Create IAM access group and attach VPN Client role
ibmcloud iam access-group-create vpn-users-my-vpc
ibmcloud iam access-group-policy-create vpn-users-my-vpc \
  --roles "VPN Client" --service-name is

# Add user and download client config
ibmcloud iam access-group-user-add vpn-users-my-vpc user@example.com
ibmcloud is vpn-server-client-configuration <VPN-SERVER-ID> --file my-vpc.ovpn
```

**Terraform:**

```hcl
resource "ibm_sm_secret_group" "vpn_certs" {
  name = "my-vpc-vpn-certs"
}

resource "ibm_sm_private_certificate_configuration_root_ca" "root_ca" {
  name        = "my-vpc-root-ca"
  common_name = "VPN Root CA"
  max_ttl     = "87600h"
}

resource "ibm_sm_private_certificate_configuration_intermediate_ca" "intermediate_ca" {
  name           = "my-vpc-intermediate-ca"
  common_name    = "VPN Intermediate CA"
  max_ttl        = "43800h"
  signing_method = "internal"
  issuer         = ibm_sm_private_certificate_configuration_root_ca.root_ca.name
}

resource "ibm_sm_private_certificate_configuration_template" "vpn_template" {
  name           = "my-vpc-vpn-template"
  ca_name        = ibm_sm_private_certificate_configuration_intermediate_ca.intermediate_ca.name
  allow_any_name = true
  server_flag    = true
  client_flag    = true
}

resource "ibm_sm_private_certificate" "vpn_cert" {
  name            = "my-vpc-vpn-server-cert"
  template        = ibm_sm_private_certificate_configuration_template.vpn_template.name
  common_name     = "vpn.my-vpc.example.com"
  ttl             = "8760h"
  secret_group_id = ibm_sm_secret_group.vpn_certs.secret_group_id
}

resource "ibm_iam_authorization_policy" "vpn_to_sm" {
  source_service_name         = "is"
  source_resource_type        = "vpn-server"
  target_service_name         = "secrets-manager"
  target_resource_instance_id = var.secrets_manager_instance_id
  roles                       = ["SecretsReader"]
}

resource "ibm_is_subnet" "vpn_subnet" {
  name            = "my-vpc-vpn-subnet"
  vpc             = ibm_is_vpc.vpc.id
  zone            = "us-south-2"
  ipv4_cidr_block = "10.240.64.0/24"
  resource_group  = ibm_resource_group.rg.id
}

resource "ibm_is_vpn_server" "vpn" {
  name                   = "my-vpc-vpn"
  certificate_crn        = ibm_sm_private_certificate.vpn_cert.crn
  client_auth_methods    = ["username"]
  client_ip_pool         = "172.21.0.0/22"
  subnets                = [ibm_is_subnet.vpn_subnet.id]
  client_dns_server_ips  = ["161.26.0.10", "161.26.0.11"]
  port                   = 443
  protocol               = "udp"
  enable_split_tunneling = true
  resource_group         = ibm_resource_group.rg.id
  depends_on             = [ibm_iam_authorization_policy.vpn_to_sm]
}

resource "ibm_is_vpn_server_route" "vpc_route" {
  vpn_server  = ibm_is_vpn_server.vpn.id
  destination = "10.240.0.0/16"
  action      = "deliver"
  name        = "vpc-route"
}

resource "ibm_is_vpn_server_route" "cse_route" {
  vpn_server  = ibm_is_vpn_server.vpn.id
  destination = "166.8.0.0/14"
  action      = "deliver"
  name        = "cse-route"
}

resource "ibm_is_vpn_server_route" "iaas_route" {
  vpn_server  = ibm_is_vpn_server.vpn.id
  destination = "161.26.0.0/16"
  action      = "deliver"
  name        = "iaas-route"
}

resource "ibm_iam_access_group" "vpn_users" {
  name = "vpn-users-my-vpc"
}

resource "ibm_iam_access_group_policy" "vpn_client" {
  access_group_id = ibm_iam_access_group.vpn_users.id
  roles           = ["VPN Client"]
  resources {
    service = "is"
  }
}
```

---

## Best Practices

### High Availability

1. **Multi-Zone**: Deploy across 3 zones
2. **Load Balancing**: Use ALB/NLB
3. **Redundant Connections**: Multiple Direct Link/VPN
4. **Health Checks**: Configure proper monitoring
5. **Auto-Scaling**: Scale based on traffic

### Security

1. **Private Endpoints**: Minimize public exposure
2. **Security Groups**: Least privilege firewall rules
3. **Network ACLs**: Subnet-level protection
4. **DDoS Protection**: Enable CIS
5. **WAF**: Protect web applications

### Performance

1. **CDN**: Use CIS for static content
2. **Direct Link**: Low-latency private connectivity
3. **Transit Gateway**: Optimize inter-VPC routing
4. **DNS**: Use CIS for global load balancing
5. **Compression**: Enable at load balancer

### Cost Optimization

1. **Private Networking**: Free data transfer
2. **Regional Traffic**: Stay within region
3. **CDN Caching**: Reduce origin requests
4. **Right-Size Bandwidth**: Match Direct Link to needs
5. **Compression**: Reduce data transfer costs
