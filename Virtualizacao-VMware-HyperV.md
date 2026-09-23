# ⚡ Virtualização & Máquinas Virtuais (VMware & Hyper-V)

Guia completo para configurar ambientes virtuais de alto desempenho para testes, labs de segurança e sistemas legados.

---

## 🟢 1. VMware Workstation Pro (Uso Pessoal Gratuito)

A Broadcom tornou o **VMware Workstation Pro** oficial e gratuitamente disponível para uso pessoal e comercial individual.

- 🔗 **Download Oficial Broadcom**: [support.broadcom.com](https://support.broadcom.com/)
- 🔗 **Download direto VMware Workstation Pro**: [vmware.com/products/workstation-pro](https://www.vmware.com/products/workstation-pro.html)

### 💡 Recomendações de Performance no VMware:
1. **Memória RAM**: Reserve sempre até 50% da sua memória física para as VMs para evitar swapping no disco hospedeiro.
2. **Virtualização de CPU**: Habilite a opção *"Virtualize Intel VT-x/EPT or AMD-V/RVI"* nas configurações do processador da VM.
3. **VMware Tools**: Instale o VMware Tools imediatamente após instalar o SO convidado para ativar aceleração 3D, resolução dinâmica e compartilhamento de área de transferência.

---

## 🟢 2. Ativação Rápida do Hyper-V Nativo no Windows

Se preferir o hipervisor nativo Tipo 1 integrado ao Windows:

Abra o PowerShell como Administrador e execute:
```powershell
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All
```
*(Reinicie o computador após concluir a instalação do recurso).*
