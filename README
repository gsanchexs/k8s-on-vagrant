# K8s cluster via Vagrant

## Projeto
Este repositório contém toda a IaC para o provisionamento de um cluster Kubernetes local focado em estudos de administração, arquitetura e observabilidade. O objetivo é realizar o bootstrapping manual do cluster para compreender a interação entre os componentes fundamentais que compõem esse ambiente.

## Arquitetura do ambiente
A topologia do laboratório é baseada em virtualização local, composta pelos seguintes elementos:

* **Host OS:** Ubuntu Desktop 24.04 (32GB RAM / i7 11th Gen).
* **Hypervisor:** Libvirt.
* **Orquestração de VMs:** Via Vagrant.
* **Nodes:**
    * 1 Master Node (Control Plane): Responsável pela gerência e API.
    * 2 Worker Nodes: Execução de workloads e serviços.

## Componentes da Stack
* **OS Base:** Ubuntu Server (Long Term Support).
* **Container Runtime:** containerd.
* **Kubernetes:** v1.28+ (ou versão estável atual).
* **Networking:** Cilium ou Flannel (No projeto utilizarei Cilium para simular um ambiente real de produção).
* **Provisionamento dos Volumes:** Será utilizado o longhorn para aplicação de manipulação dos PVCs.

## Status do Desenvolvimento
O projeto encontra-se na fase de estruturação do esqueleto de diretórios e definição das especificações de hardware das máquinas virtuais no Vagrantfile. Toda nova evolução durante toda a fase do projeto será disponibilizada aqui sempre que possível.