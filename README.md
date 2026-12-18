# Infraestructura de Xarxa Empresarial

Aquest repositori conté la documentació tècnica, els esquemes de xarxa, les taules d'adreçament IP i els scripts de configuració del nostre projecte d'infraestructura de xarxa empresarial.

## Objectiu del projecte
Dissenyar i desplegar una xarxa corporativa segmentada i segura, independentment del sector de l'empresa, estructurada en dues branques principals protegides per firewalls:
- **Zona DMZ:** Amb un servidor principal (Proxmox) per a la virtualització de serveis de seguretat (Wazuh / SOC) i serveis bàsics (DHCP, DNS i altres pendents de definir), juntament amb el servidor web i la base de dades.
- **Xarxa Empresarial:** Segmentada en VLANs segons departaments i permisos (administradors, manteniment, comercials, etc.).
- **Còpies de seguretat:** Zona aïllada amb un NAS dedicat.
- **Seguretat i proves:** Entorn de proves amb Kali Linux.

## Estructura de carpetes
- `/docs`: Documentació del projecte, justificacions de maquinari i taules IP.
- `/scripts`: Scripts de configuració i desplegament de serveis.
- `/configs`: Fitxers de configuració de xarxa, firewalls, VLANs i serveis.
- `/diagrams`: Esquemes lògics i físics de la topologia de xarxa.
