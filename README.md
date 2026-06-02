# DNS
listen-address=192.168.100.2

server=8.8.8.8

 

# HQ-RTR

address=/hq-rtr.au-team.irpo/172.16.1.2

ptr-record=2.1.16.172.in-addr.arpa,hq-rtr.au-team.irpo

 

# BR-RTR

address=/br-rtr.au-team.irpo/172.16.2.2

 

# HQ-SRV

address=/hq-srv.au-team.irpo/192.168.100.2

ptr-record=2.100.168.192.in-addr.arpa,hq-srv.au-team.irpo

 

# HQ-CLI

address=/hq-cli.au-team.irpo/192.168.200.2

ptr-record=2.200.168.192.in-addr.arpa,hq-cli.au-team.irpo

 

# BR-SRV

address=/br-srv.au-team.irpo/192.168.3.2

 

# ISP

address=/docker.au-team.irpo/172.16.1.1

address=/web.au-team.irpo/172.16.2.1