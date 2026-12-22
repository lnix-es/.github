<p align="center">
  <img src="banner.jpeg" alt="LNix — Infraestructura moderna, automatizada y segura por diseño" width="100%">
</p>

<h1 align="center">Tu infraestructura, convertida en código.<br>Segura desde el primer commit.</h1>

<p align="center">
  Modernizamos, automatizamos e integramos IA en la infraestructura de organizaciones que
  <b>no se pueden permitir que algo falle</b>.
</p>

<p align="center">
  <a href="https://lnix.es"><img alt="Web" src="https://img.shields.io/badge/web-lnix.es-0F2341?style=for-the-badge"></a>
  <a href="mailto:contacto@lnix.es"><img alt="Contacto" src="https://img.shields.io/badge/contacto-contacto%40lnix.es-F28C28?style=for-the-badge"></a>
  <img alt="ENS" src="https://img.shields.io/badge/alineado_con-ENS_·_CCN--STIC-0F2341?style=for-the-badge">
</p>

---

## ⚡ Resultados, no promesas

<table>
<tr>
<td align="center" width="33%"><h3>De semanas a horas</h3>Puesta en servicio de puestos de trabajo automatizando el despliegue de sistemas</td>
<td align="center" width="33%"><h3>Cero cambios a mano</h3>Infraestructura bajo ENS desplegada como código, repetible y auditable</td>
<td align="center" width="33%"><h3>Minutos, no días</h3>Tareas administrativas masivas automatizadas con validación y registro</td>
</tr>
<tr>
<td align="center"><h3>Administradores formados</h3>Programas de formación técnica en sistemas para equipos de administración</td>
<td align="center"><h3>Charlas de IA</h3>Divulgación práctica de IA aplicada a la operación de IT</td>
<td align="center"><h3>Linux + Windows</h3>Entornos híbridos reales, no solo de laboratorio</td>
</tr>
</table>

## 🧭 De dónde venimos

LNix nace de **años operando infraestructura crítica en el sector público y entornos regulados**,
donde una caída no es una molestia, es un problema operativo, y donde cada cambio tiene que
cumplir el **Esquema Nacional de Seguridad**.

Allí también **formamos a administradores de sistemas** y dimos **charlas de IA aplicada**: enseñar
nos obligó a entender cada tecnología a fondo, no solo a usarla.

Aprendimos tres cosas que hoy aplicamos a cada cliente:

1. **Lo que se hace a mano se acaba rompiendo.** Si se repite, se automatiza.
2. **La seguridad no se añade al final.** Se diseña desde el primer día.
3. **La tecnología está para devolverle tiempo a las personas**, no para quitárselo.

## 🛠️ En qué somos fuertes

| | Objetivo | Cómo |
|---|---|---|
| 🏗️ **Modernizar** | Dejar atrás servidores montados a mano que nadie se atreve a tocar | Migración y consolidación, virtualización (VMware, Proxmox, Hyper-V), nube e infraestructura como código |
| ⚙️ **Automatizar** | Que las tareas repetitivas se hagan solas, siempre igual y sin errores | Ansible, Terraform, pipelines CI/CD, PowerShell y Python |
| 🤖 **Integrar IA** | Que tu equipo encuentre respuestas en segundos y deje de apagar fuegos | Asistentes sobre tu documentación, análisis de incidencias y automatización inteligente |
| 📈 **Fiabilidad (SRE)** | Enterarte de los problemas antes que tus usuarios y que cada incidente deje una lección | Observabilidad (Prometheus, Grafana, Loki, Zabbix), alertado, gestión de incidencias, postmortems, runbooks y despliegues offline para entornos aislados |
| 🪟 **Windows a fondo** | Que tu entorno Microsoft deje de ser una caja negra | Active Directory, GPO, Exchange, SharePoint, MECM/SCCM, WSUS, Hyper-V y despliegue de puestos (MDT/WDS) |
| 🛡️ **Asegurar** | Cumplir el ENS sin frenar el negocio | Bastionado, auditoría técnica y evidencias automáticas, integrados en todo lo anterior |
| 🎓 **Formar** | Que tu equipo domine lo que montamos y no dependa de nadie | Cursos propios de PowerShell, Bash, Git, Ansible, Terraform, Hyper-V, Vagrant y Packer; itinerarios de administración de sistemas y charlas de IA aplicada |

## 🏛️ Plataformas que hemos diseñado

- **Laboratorios bajo demanda** (*Lab-as-Code*) para formación en redes y ciberseguridad: control plane propio, RBAC, auditoría inmutable, entornos con caducidad automática.
- **Nube híbrida** on-prem + nube + nodo desplegado en campo, con red cifrada, identidad común y bus de datos, reproducible desde cero.
- **Plataforma DevSecOps on-prem** con PKI propia, DNS, proxy inverso, secretos (Vault), inventario (NetBox), monitorización y automatización (AWX/Semaphore).
- **Despliegues air-gapped**: plataformas completas que se instalan sin acceso a Internet, con imágenes y paquetes empaquetados y verificados.
- **Monitor distribuido de enlaces de red** (SNMP/OSPF) con sensores en Go y estado compartido tolerante a fallos.
- **ERP con IA local** (LLM on-prem) diseñado con arquitectura hexagonal y ADRs.

## 🚀 En qué estamos trabajando

Proyectos abiertos que muestran **cómo trabajamos**. Úsalos, estúdialos y mejóralos: las *issues* y los *pull requests* son bienvenidos.

| Proyecto | Qué resuelve |
|---|---|
| 🛡️ [**ens-linux-hardening**](https://github.com/lnix-es/ens-linux-hardening) | Bastionado Linux orientado al ENS con un solo comando. Rol de Ansible idempotente y validado en CI |
| 🔍 [**ens-linux-audit**](https://github.com/lnix-es/ens-linux-audit) | ¿Cómo de bastionado está tu servidor? 20 controles en segundos, con salida JSON para tu SIEM o pipeline |
| 🏗️ [**terraform-proxmox-ens-vm**](https://github.com/lnix-es/terraform-proxmox-ens-vm) | VMs en Proxmox que nacen seguras: solo acceso por clave, VLAN y firewall desde el minuto cero |
| 📊 [**itsm-incident-analytics**](https://github.com/lnix-es/itsm-incident-analytics) | Descubre qué está rompiendo tu SLA. Spoiler: casi nunca es la prioridad, son las reasignaciones |
| 📈 [**sre-observability-stack**](https://github.com/lnix-es/sre-observability-stack) | Observabilidad en un comando con SLO, error budget y alertas por burn rate, con tests unitarios de las alertas |
| 👥 [**ad-bulk-provisioning**](https://github.com/lnix-es/ad-bulk-provisioning) | Altas masivas en Active Directory con ensayo previo, nombres sin colisiones y registro auditable |

> **Así encajan:** `terraform` crea la VM → `ansible` la bastiona → `audit` genera la evidencia.
> Infraestructura reproducible, segura y con evidencias, de principio a fin.

## 🤝 Nuestros principios

```text
1. Medir         →  Antes de cambiar nada, entender el estado real con datos.
2. Priorizar     →  Primero lo que más tiempo o riesgo quita.
3. Código        →  Todo como código versionado. Nada de "solo lo sabe tocar fulano".
4. Compartir     →  Documentación y formación para que cualquiera pueda mantenerlo.
```

## 🧰 Stack

<p>
  <img alt="Terraform" src="https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white">
  <img alt="Ansible" src="https://img.shields.io/badge/Ansible-EE0000?logo=ansible&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white">
  <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white">
  <img alt="Jenkins" src="https://img.shields.io/badge/Jenkins-D24939?logo=jenkins&logoColor=white">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black">
  <img alt="VMware" src="https://img.shields.io/badge/VMware-607078?logo=vmware&logoColor=white">
  <img alt="Proxmox" src="https://img.shields.io/badge/Proxmox-E57000?logo=proxmox&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
  <img alt="PowerShell" src="https://img.shields.io/badge/PowerShell-5391FE?logo=powershell&logoColor=white">
  <img alt="Windows Server" src="https://img.shields.io/badge/Windows_Server-0078D4?logo=windows&logoColor=white">
  <img alt="Active Directory" src="https://img.shields.io/badge/Active_Directory-0078D4?logo=microsoft&logoColor=white">
  <img alt="Hyper-V" src="https://img.shields.io/badge/Hyper--V-0078D4?logo=microsoft&logoColor=white">
  <img alt="MECM" src="https://img.shields.io/badge/MECM%2FSCCM-0078D4?logo=microsoft&logoColor=white">
  <img alt="Exchange" src="https://img.shields.io/badge/Exchange-0078D4?logo=microsoftexchange&logoColor=white">
  <img alt="Zabbix" src="https://img.shields.io/badge/Zabbix-D40000?logo=zabbix&logoColor=white">
  <img alt="Git" src="https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white">
  <img alt="Prometheus" src="https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white">
  <img alt="Grafana" src="https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white">
  <img alt="Vault" src="https://img.shields.io/badge/Vault-FFEC6E?logo=vault&logoColor=black">
  <img alt="Go" src="https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
  <img alt="Keycloak" src="https://img.shields.io/badge/Keycloak-4D4D4D?logo=keycloak&logoColor=white">
  <img alt="WireGuard" src="https://img.shields.io/badge/WireGuard-88171A?logo=wireguard&logoColor=white">
  <img alt="Ollama" src="https://img.shields.io/badge/Ollama-000000?logo=ollama&logoColor=white">
</p>

---

<h3 align="center">¿Tu infraestructura depende de una persona, de un Excel o de la suerte?</h3>
<p align="center">
  Sigue <b>LNix</b> para ver nuevos proyectos y mejoras. ¿Ideas o dudas? <a href="mailto:contacto@lnix.es"><b>contacto@lnix.es</b></a>
</p>
