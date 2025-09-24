FROM ubuntu:20.04

RUN apt update -y && apt install munge -y && apt install vim -y && apt install build-essential -y && apt install git -y && apt-get install mariadb-server -y && apt install wget -y

ARG DEBIAN_FRONTEND=noninteractive
RUN apt install slurmd slurm-client slurmctld -y
RUN apt install sudo -y && apt install python3.9 python3-pip -y && useradd -m admin -s /usr/bin/bash -d /home/admin && echo "admin:admin" | chpasswd && adduser admin sudo && echo "admin     ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers 

RUN apt update -y && apt install libopenmpi-dev -y && pip3 install mpi4py

COPY --chown=1000:1000 --chmod=755 slurm.conf /etc/slurm-llnl/
COPY --chown=1000:1000 --chmod=755 cgroup.conf /etc/slurm-llnl/

# Install dependencies
RUN apt-get update -y \
    && apt-get install -y \
    build-essential \
    curl \
    bzip2 \
    tcl \
    tcl8.6-dev

# Install & configure Modules: https://modules.readthedocs.io/en/latest/INSTALL.html
RUN curl -LO https://github.com/envmodules/modules/releases/download/v5.6.0/modules-5.6.0.tar.bz2 \
    && tar -xjvf modules-5.6.0.tar.bz2
WORKDIR "/modules-5.6.0"
RUN ./configure --prefix=/usr/share/Modules --modulefilesdir=/etc/modulefiles
RUN make && make install
RUN ln -s /usr/share/Modules/init/profile.sh /etc/profile.d/modules.sh
RUN ln -s /usr/share/Modules/init/profile.csh /etc/profile.d/modules.csh
RUN echo "if ! shopt -q login_shell; then . /usr/share/Modules/init/bash; fi" >> /etc/bash.bashrc

# Install modules
COPY --chown=1000:1000 --chmod=755 ./install-modules.sh /etc/src/install-modules.sh
RUN /etc/src/install-modules.sh

# Add modulefiles for installed software
RUN mkdir -p /etc/modulefiles/bcftools
COPY --chown=1000:1000 --chmod=755 modulefiles/bcftools/1.10.2 /etc/modulefiles/bcftools/1.10.2

# Install Nextflow
RUN apt update -y && apt install -y openjdk-17-jre
RUN curl -s https://get.nextflow.io | bash
RUN mv nextflow /usr/local/bin/
RUN chmod +x /usr/local/bin/nextflow

EXPOSE 6817 6818 6819 3306 

RUN apt-get install -y language-pack-en-base

ENV LANG=en_US.UTF-8
ENV LANGUAGE=en_US
ENV LC_ALL=en_US.UTF-8

COPY --chown=1000:1000 --chmod=755 docker-entrypoint.sh /etc/slurm-llnl/docker-entrypoint.sh
WORKDIR /home/admin
ENTRYPOINT ["sh", "/etc/slurm-llnl/docker-entrypoint.sh"]
