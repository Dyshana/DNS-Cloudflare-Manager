# DNS Cloudflare Manager

![Version](https://img.shields.io/badge/version-3.1%20beta-orange)
![Platform](https://img.shields.io/badge/Windows-11%20x64-0078D4)

**Proyecto independiente, no oficial de Cloudflare / Independent project, not affiliated with Cloudflare.**

[Castellano](#castellano) · [English](#english) · [Releases](https://github.com/Dyshana/DNS-Cloudflare-Manager/releases) · [Historial / Changelog](CHANGELOG.md)

## Descarga / Download

[**Descargar v3.1 Beta / Download v3.1 Beta (ZIP)**](https://github.com/Dyshana/DNS-Cloudflare-Manager/releases/download/v3.1.0-beta/DNS_Cloudflare_Manager_3.1_con_manuales_ES_EN.zip) · [Release notes](https://github.com/Dyshana/DNS-Cloudflare-Manager/releases/tag/v3.1.0-beta)

Windows 11 x64 · 1.20 MB · Portable · ES/EN PDF manuals

SHA-256 (GitHub asset): `b178d4ba55259c839b5507e1f5a77bce4a6f6e4800bb31440148c2379ab853d3`

## Castellano

Aplicación portable para gestionar las DNS de Windows 11 de 64 bits, con interfaz gráfica en castellano.

### Funciones de la versión 3.1

- Selección de adaptadores Ethernet y Wi-Fi.
- Perfiles Cloudflare estándar, bloqueo de malware y protección familiar.
- IPv4, IPv6 y direcciones DNS personalizadas.
- DNS sobre HTTPS (DoH) para los tres perfiles Cloudflare: modo estricto o con alternativa sin cifrar.
- Detección del perfil configurado, limpieza de caché y pruebas de resolución.
- Comparación de latencia: mediana de tres consultas por servidor IPv4.
- Copias de seguridad, intento de reversión ante errores y herramienta de recuperación independiente.
- Manuales PDF en castellano e inglés incluidos en el paquete de distribución.

| Perfil | IPv4 primaria / secundaria | IPv6 primaria / secundaria |
|---|---|---|
| Estándar | 1.1.1.1 / 1.0.0.1 | 2606:4700:4700::1111 / 2606:4700:4700::1001 |
| Malware | 1.1.1.2 / 1.0.0.2 | 2606:4700:4700::1112 / 2606:4700:4700::1002 |
| Familiar | 1.1.1.3 / 1.0.0.3 | 2606:4700:4700::1113 / 2606:4700:4700::1003 |

### Instalación y uso

El paquete de distribución v3.1 Beta está disponible en el enlace de descarga anterior.

1. Descarga y extrae el ZIP completo.
2. Abre `DNS_Cloudflare_Manager_3.1.exe`.
3. Solicita permisos de administrador para modificar la configuración.
4. Selecciona el adaptador y el perfil DNS.
5. Aplica la configuración deseada y comprueba la resolución.

Si la interfaz no se abre, utiliza `Iniciar_alternativo.cmd`. Para recuperar la configuración, utiliza `Recuperar_DNS.cmd` como administrador. Restaura primero los adaptadores modificados y después el DoH global, si procede. Cerrar o borrar la aplicación no restaura automáticamente las DNS.

### Estado y limitaciones

Versión beta: compilación cruzada y pruebas unitarias de validación de direcciones realizadas según las notas de desarrollo. Pendiente de pruebas funcionales en Windows 11. El ejecutable no está firmado digitalmente. No desactives el antivirus. DoH es una configuración global por dirección del servidor; la detección de perfil no demuestra que las consultas estén cifradas. El filtrado DNS no sustituye al antivirus. No se instala WARP ni un servicio DNS adicional.

## English

A portable graphical DNS manager for 64-bit Windows 11. The current UI is in Spanish; documentation is available in Spanish and English.

### Features

- Ethernet and Wi-Fi adapter selection.
- Standard, malware-blocking and family Cloudflare DNS profiles.
- IPv4, IPv6 and custom DNS addresses.
- Strict DNS over HTTPS (DoH) or encrypted DNS with unencrypted fallback, for the three Cloudflare profiles.
- Configured profile detection, cache flushing and DNS resolution checks.
- DNS latency comparison using the median of three queries per IPv4 server.
- Configuration backup, attempted rollback on errors and standalone recovery tool.
- Spanish and English PDF manuals in the distribution package.

### Getting started

The v3.1 Beta distribution package is available using the download link above.

1. Download and fully extract the ZIP.
2. Launch `DNS_Cloudflare_Manager_3.1.exe`.
3. Request administrator permissions when changing DNS settings.
4. Select your adapter and DNS profile.
5. Apply the desired settings and verify resolution.

If the main window does not open, try `Iniciar_alternativo.cmd`. Use `Recuperar_DNS.cmd` as administrator to recover the configuration. Restore modified adapters first, then global DoH settings if applicable. Closing or deleting the application does not undo Windows DNS changes.

### Status and limitations

Beta software. Cross-compilation and address-validation unit tests are reported in the development notes; real Windows 11 functional testing is pending. The executable is unsigned. Do not disable your antivirus. Configured DoH status is not proof of encrypted traffic. DoH settings are global per DNS server address. DNS filtering is not a replacement for antivirus software.

## Technical documentation / Documentación técnica

- [Cloudflare 1.1.1.1](https://developers.cloudflare.com/1.1.1.1/setup/)
- [Microsoft DNS Client DoH](https://learn.microsoft.com/powershell/module/dnsclient/set-dnsclientdohserveraddress)
- [Microsoft IPv6 guidance](https://learn.microsoft.com/troubleshoot/windows-server/networking/configure-ipv6-in-windows)
- [Cloudflare connection check](https://1.1.1.1/help)

Maintainer / Responsable: [Dyshana](https://github.com/Dyshana).
