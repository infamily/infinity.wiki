.:en

Understanding software is a bit like understanding how a light bulb works:
> _*you plug it into power grid, turn it on, and it lights up.*_

Infinity is a piece of software. How do you run it?
## Locally
> git clone git@github.com:infamily/infinity.git<br>
> cd infinity<br>
> docker-compose up

<a href="https://raw.githubusercontent.com/wiki/infamily/infinity/assets/cf825af3762fc9caef40e3009-infinity-server.mp4"> ![](https://raw.githubusercontent.com/wiki/infamily/infinity/assets/464ecbad615117c8ce9e0d3df-infinity-server.png) </a>

Get `git` ([how to](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)), and `docker-compose` ([how to](https://docs.docker.com/compose/install/#install-compose), :point_right: [tip](https://dl.bintray.com/docker-compose/master/)) before that.

## Remotely
> - Create one Ubuntu 16.04 server.
> - Map the DNS A records to the server domain (e.g., mydomain.com)
> - Make sure you can `ssh root@mydomain.com`
> - Locally install ansible (at least ansible version 2.4.0.0)
> - Install locally:
>     - `ansible-galaxy install thefinn93.letsencrypt` (use at least ansible version 2.4.0.0)
> - Add "inf.li with mydomain.com:
>     - ./deploy/ansible/site.yml
>     - ./deploy/ansible/inventories/staging/hosts
> - Rename file:
>     - ./deploy/ansible/inventories/staging/host_vars/inf.li -> mydomain.com
> - Review, change to your repo:
>       ./deploy/ansible/roles/prepare/vars/main.yml
> - Type, and wait for the server will be fully set up:
>     - `ansible-playbook -v -i deploy/ansible/inventories/staging deploy/ansible/site.yml --extra-vars="scenario=init"`
> - Run command to deploy:
>     - `ANSIBLE_VAULT_PASSWORD_FILE=.vault_password.txt ansible-playbook -v -i deploy/ansible/inventories/staging deploy/ansible/site.yml`
> - Finally, visit the:
>     - https://mydomain.com