bash
# 系统基础配置
sysname USG6600
clock timezone Beijing add 08:00:00
user-interface vty 0 4
 authentication-mode aaa
 aaa
  local-user admin password irreversible-cipher $1a$8s9d$789sdf789sdf789sdf/
  local-user admin privilege level 15
  local-user admin service-type ssh http https

# 接口配置
interface GigabitEthernet 0/0/0
 ip address 202.XX.XX.1 255.255.255.0
 zone untrust
interface GigabitEthernet 0/0/1
 ip address 192.168.0.1 255.255.255.0
 zone trust

# 路由配置
ip route-static 0.0.0.0 0.0.0.0 202.XX.XX.254
ip route-static 192.168.1.0 255.255.255.0 192.168.0.2
ip route-static 192.168.2.0 255.255.255.0 192.168.0.3
ip route-static 192.168.3.0 255.255.255.0 192.168.0.4
ip route-static 192.168.4.0 255.255.255.0 192.168.0.5

# NAT配置
nat address-group 1 202.XX.XX.10 202.XX.XX.20
nat policy source-nat
 rule 10 permit source 192.168.0.0 0.0.255.255 destination 0.0.0.0 0.0.0.0
 rule 10 action source-nat address-group 1
nat server protocol tcp global 202.XX.XX.10 80 inside 192.168.4.10 80

# 访问控制策略
ip address-set campus_network type object
 address 1 192.168.0.0 255.255.0.0
ip address-set core_server type object
 address 1 192.168.4.0 255.255.255.0
service-set common_service type object
 service 1 tcp destination-port 80
 service 2 tcp destination-port 443
security-policy
 rule 10 permit source address-set campus_network destination address-set core_server service-set common_service
 rule 20 deny source any destination address-set core_server service any

# 入侵检测配置
ips signature-update enable
ips policy
 rule 10 permit source any destination any
 rule 10 action detect attack-type all
 rule 10 action block

# VPN配置
pki import-certificate local ssl-cert pem filename cert.pem key filename key.pem
ssl vpn server
 ssl certificate ssl-cert
 ssl protocol tlsv1.3
ipsec proposal ipsec-prop
 encryption-algorithm aes-256
 authentication-algorithm sha256
ipsec policy ipsec-policy 10 isakmp
 proposal ipsec-prop
 pre-shared-key simple Xy123456!
 security acl 3000
acl number 3000
 rule permit ip source 192.168.5.0 0.0.0.255 destination 192.168.0.0 0.0.255.255

# 日志配置
info-center enable
info-center loghost 192.168.0.100# -
高校网路防火墙部署代码
