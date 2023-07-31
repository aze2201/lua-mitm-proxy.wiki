# MITM proxy in OpenResty project
This OpenResty-based MITM Proxy allows cybersecurity teams to investigate HTTPS traffic for security analysis and debugging purposes. It provides a platform to intercept and inspect encrypted HTTPS communication, aiding in the identification of potential security threats or vulnerabilities.

## Repository link
[Source code](https://github.com/aze2201/lua-mitm-proxy)

## Project Goals

Intercept and inspect HTTPS traffic without terminating SSL/TLS connections.
Facilitate security professionals in analyzing and understanding HTTPS communication.
Enable the investigation of potential security threats or vulnerabilities.


## Motivation
Enhancing HTTPS Traffic Interception with OpenResty (NGINX+Lua)

Various open-source projects are available for intercepting HTTPS traffic. Python, being a widely-used programming language, offers a comprehensive library that simplifies TCP traffic management with the HTTP library. However, it's essential to note that Python's performance might be comparatively slower when compared to C and Luajit, which is leveraged by OpenResty (NGINX+Lua).

Our primary objective is to significantly improve the performance of HTTPS traffic interception. By utilizing OpenResty's efficient NGINX+Lua framework, we aim to deliver a high-performance solution for managing HTTPS communication while maintaining security and reliability.

Join us on this journey to enhance HTTPS traffic interception capabilities and explore the benefits of the OpenResty platform.

Stay tuned for updates and further developments as we optimize performance and security in HTTPS traffic interception.

## How it works
The Man-in-the-Middle (MitM) Proxy is designed to intercept HTTPS traffic and facilitate investigation for security analysis and debugging purposes. When a user's browser resolves a domain to the host where the MitM Proxy is located, the proxy generates a new certificate pair for that host and forwards the request to the original destination. To find the requested original host, the proxy leverages Google Public DNS servers.

![Sequence diagram](https://github.com/aze2201/lua-mitm-proxy/blob/main/assetes/mitm-flow.png)

## Lua library
- ngx.ssl (native)
- lua-resty-http
- luajit-brotli
- lua-zlib
- lua-cjson


## Content-Encoding
- br
- gz

## How to install

```
$ git clone git@github.com:aze2201/lua-mitm-proxy.git
$ cd lua-mitm-proxy
$ make build
$ # you can tag image to latest
$ make tag
```

### Start app
```docker-compose --env-file variables.env up```

## Folder structure
Currently all LUA rules are under `nginx.conf` file. Depending on the complexity that arises in the future, I will separate them.

## Example 
response saved on `/tmp/response.txt`
![Example](https://github.com/aze2201/lua-mitm-proxy/blob/main/assetes/intercept_response.png)


## Limitation

### Websocket
- Currently not supported, but we're working on it. Based on community interest,I will improve and add this feature. Stay tuned for updates.
### openssl
 - Currently LUA script rely on `os.execute()` method to generate certificate. Unfortunatelly, because of limited time, I could not find better solution to sign certificates using lua library yet. Stay tuned for updates.

## Support me
[buymeacoffee](https://bmc.link/2kfAp0elyz)
