# Simple Reverse Proxy Setup Test

## Getting Started

- Start with `docker compose up -d`
- Traefik dashboard is available at [http://127.0.0.1:8081/dashboard/](http://127.0.0.1:8081/dashboard/)
- Services should only be accessed through Traefik and not exposed directly
- Accessing [/hello1](http://127.0.0.1:8081/hello1) seems to work

Please review the open TODOs.

You do not need to answer all of the questions, but the more you complete, the better you can showcase your skills. The exercise is intended to take 1–2 hours, so please do not spend significantly more time on it. We also ask that you keep track of the time you spend and include it with your submission. In addition, let us know whether you used any LLMs and, if so, to what extent.

To submit your work, clone this public repository locally, create a new private repository, and push the code there. Then grant access to [@LuiseBrandenburger](https://github.com/LuiseBrandenburger), [@JonathanHaudenschild-TsB](https://github.com/JonathanHaudenschild-TsB), and [@julizet](https://github.com/julizet) so we can review your answers. 

Please work in your usual way and include a short README documenting your thought process, what you tried, and what worked or did not work. If anything is unclear, please do not hesitate to reach out.

---

# TODOs

## Why does clicking on `works.txt` in `/hello1` return not found?

I get a 404, but it should show the text `this works`.

- Can I fix this in Traefik?
- Can I fix this in the compose?

---

## Why does [/hello2](http://127.0.0.1:8081/hello2) not work at all?

Starting the container manually and then checking the server works just fine:

```
jmk@tpe14 ~> docker run -d --rm --name web-test -p 8888:8000 crccheck/hello-world
Trying to pull docker.io/crccheck/hello-world:latest...
Getting image source signatures
Copying blob e685c5c858e3 done   |
Copying blob 7bf3c383dbcd done   |
Copying config 24349d78cb done   |
Writing manifest to image destination
67e32a6746ba9387d68cdd923fdca10f58277f1a41338eaa87bd56dd0b5fe16b

jmk@tpe14 ~ [7]> curl http://127.0.0.1:8888/
<pre>
Hello World


                                       ##         .
                                 ## ## ##        ==
                              ## ## ## ## ##    ===
                           /""""""""""""""""\___/ ===
                      ~~~ {~~ ~~~~ ~~~ ~~~~ ~~ ~ /  ===- ~~~
                           \______ o          _,/
                            \      \       _,'
                             `'--.._\..--''
</pre>
```

- Configuration and Traefik labels are nearly identical for the `simple-http-server` and `hello-world` services, so it should work.
- Check if the service shows up in the Traefik dashboard.
- Do I need to change the Traefik config or the compose file?

---

## (Optional) How would you add HTTP basic auth to `/hello1` for security?

---

## (Optional) How would you add a `/ping` endpoint for an easy way to check if Traefik is up?

Reference: [https://doc.traefik.io/traefik/reference/install-configuration/observability/healthcheck/](https://doc.traefik.io/traefik/reference/install-configuration/observability/healthcheck/)

---

## (Optional) Add Vaultwarden as a new service

Add [vaultwarden](https://github.com/dani-garcia/vaultwarden) as a new service to the compose file and make it accessible locally via Traefik.

**Note:** Vaultwarden's frontend is a Single Page Application (SPA).

- How do I configure Traefik to route to it?

If you could not complete the previous Traefik-related tasks because you do not have prior practical experience with Traefik, outline how you would deploy the service without it. Specify the alternative solution you would use, explain the deployment setup, and justify the advantages of your approach.

---

## What else before hosting this?

Write down what else would be needed before putting this on the internet. We already have a server.

