values for ssh hostname config: `~/.ssh/config`

```$ vim ~/.ssh/config```


```
# FLVNT-WEB APP
# ---------------------------------------------

# flvnt-web-prod-01
# instance: micro  id: i-2532aee3
# elb: FLVNT-web-373618098.us-west-2.elb.amazonaws.com
# public-dns: ec2-52-26-88-253.us-west-2.compute.amazonaws.com
# created:  2015-09
Host flvnt-web-prod-01
    identityfile ~/.ssh/keypairs/flvnt-web.pem
    user ubuntu
    ForwardAgent yes
    hostname 52.26.88.253

# flvnt-web-stage-01
# instance: micro  id: i-xxxxxxxx
# elb: ec2-xx-xxx-xxx-xxx.us-west-2.compute.amazonaws.com
# created:  2015-09
Host flvnt-web-stage-01
    identityfile ~/.ssh/keypairs/flvnt-web.pem
    user ubuntu
    ForwardAgent yes
    hostname 54.xxx.xxx.xxx

```