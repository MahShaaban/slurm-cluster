FROM ubuntu:20.04

RUN apt update -y && apt install munge -y && apt install vim -y && apt install build-essential -y && apt install git -y && apt-get install mariadb-server -y && apt install wget -y

ARG DEBIAN_FRONTEND=noninteractive
RUN apt install slurmd slurm-client -y
RUN apt install sudo -y && apt install python3.9 python3-pip -y && useradd -m admin -s /usr/bin/bash -d /home/admin && echo "admin:admin" | chpasswd && adduser admin sudo && echo "admin     ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers

COPY --chown=1000:1000 --chmod=755 slurm.conf /etc/slurm-llnl/
COPY --chown=1000:1000 --chmod=755 cgroup.conf /etc/slurm-llnl/
COPY --chown=1000:1000 --chmod=755 docker-entrypoint.sh /etc/slurm-llnl/

EXPOSE 6817 6818 6819  

RUN apt update -y && apt install libopenmpi-dev -y && pip3 install mpi4py

COPY --chown=1000:1000 --chmod=755 docker-entrypoint.sh /etc/slurm-llnl/docker-entrypoint.sh
WORKDIR /home/admin
ENTRYPOINT ["sh", "/etc/slurm-llnl/docker-entrypoint.sh"]