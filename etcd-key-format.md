### TRS路由规则中etcd的key表示

#### 1. TRS路由规则以用户中心为例在etcd中的key-value格式为：

##### /routes/passport-bu/configs  BU的基础配置

```
mode: dual-az # single-az/dual-region
region: cn-east-3

```

##### /routes/passport-bu/gateway  ELB四层网管的路由配置

```
      configs:
        level: l4
      routes:
        <monitor-1>: // server group 
          - precedence: 1 // 固定为1
            version: 100
            route-algorithm: weighted-round-roubin # user-based
            route:
              - weight: 1
                tags:
                  endpoint: 10.0.1.1 
              - weight: 1
                tags:
                  endpoint: 10.0.1.2
              - weight: 90
                tags:
                  zone: az3
```

##### /routes/passport-bu/service-gateway-az1

```
     matcher:
	     user-id-match:
		     header:
			     user-id: 123*
      configs:
        az1-host: kong-az1.t3go.com
        az2-host: kong-az1.t3go.com // 域名为什么是不一样的？
      routes:
        <services-1>: // 具体的值得含义
          - precedence: 2
            version: 100
			 match: //当没有匹配规则的时候，该级为空
				refer: user-id-match 
            route-algorithm: weighted-round-roubin # user-based
            route:
              - weight: 10
                tags:
                  version: v1.1
					zone: az1
              - weight: 90
                tags:
                  version: v1.0
					zone: az1
          - precedence: 1
            version: 100
            route-algorithm: weighted-round-roubin # user-based
            route:
              - weight: 100
                tags:
					zone: az1
              - weight: 0
                tags:
					zone: az2


```