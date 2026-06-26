# NIST-project-Ransomware
Plan de Respuesta a Incidente de Ransomware — TechCo

Basado en el Marco de Ciberseguridad NIST CSF

Autor: Raúl Martín

Asistido por: Claude (Anthropic) — informe generado con asistencia de IA

Fecha: Junio 2026

Centro: 4Geeks Academy — Bootcamp de Ciberseguridad


📋 Índice


Resumen del Incidente
Identificación
Protección
Detección
Respuesta
Recuperación
Mejora Continua



1. Resumen del Incidente

TechCo, empresa de servicios en la nube, fue víctima de un ataque de ransomware con el siguiente vector y alcance:

ParámetroDetalleVector inicialPhishing — adjunto malicioso disfrazado de facturaPropagaciónRed interna sin segmentaciónSistemas afectadosServidor de archivos, base de datos de clientes, backupsImpacto económicoRescate exigido: 50 BTC (~$1.000.000 USD)Plazo del rescate72 horas bajo amenaza de eliminación permanenteFallo críticoLos backups estaban en la misma red y también fueron cifrados


2. Identificación (Identify)


Función NIST ID — Desarrollar comprensión organizacional para gestionar el riesgo de ciberseguridad sobre sistemas, activos, datos y capacidades.



2.1 Activos Críticos Afectados

ActivoCriticidadImpactoServidor de archivosAltaPérdida de operatividad diariaBase de datos de clientesCríticaExposición de datos personales y financieros (GDPR/LOPD)Sistemas de backupAltaEliminación de la última línea de recuperaciónInfraestructura de redAltaPropagación sin restricción

2.2 Vulnerabilidades que Facilitaron el Ataque


Falta de segmentación de red (VLAN/DMZ): el ransomware se propagó lateralmente sin barreras, alcanzando incluso los backups.
Ausencia de filtrado de correo avanzado: el email de phishing no fue bloqueado ni marcado como sospechoso.
Falta de concienciación del empleado: el usuario descargó y ejecutó un adjunto sin verificar la fuente.
Backups en la misma red de producción: violación del principio 3-2-1 de copias de seguridad.
Sin monitorización en tiempo real: la propagación no fue detectada hasta fases avanzadas.
Posible ausencia de principio de mínimo privilegio: el ransomware pudo acceder a múltiples sistemas desde un único punto de entrada.


2.3 Alcance del Compromiso

El ataque comprometió la tríada CIA de forma global:


Confidencialidad: datos de clientes potencialmente exfiltrados.
Integridad: archivos cifrados y corrompidos.
Disponibilidad: sistemas de producción y backups fuera de servicio.



3. Protección (Protect)


Función NIST PR — Desarrollar e implementar salvaguardas para garantizar la entrega de servicios críticos.



3.1 Controles Técnicos que Debían Existir

Segmentación de red


Implementar VLANs separadas para producción, backups y usuarios.
Aislar los backups en una red sin acceso directo desde endpoints de usuario.
Desplegar firewall interno con reglas de denegación por defecto entre segmentos.


Protección del endpoint


EDR (Endpoint Detection and Response) en todos los equipos — detección de comportamiento anómalo de cifrado masivo.
Antivirus/antimalware con actualizaciones automáticas.
Bloqueo de ejecución de macros en documentos Office por defecto.


Gestión de correo


Filtro antispam y antiphishing (SPF, DKIM, DMARC configurados correctamente).
Sandboxing de adjuntos antes de su entrega al usuario.
Bloqueo de extensiones ejecutables (.exe, .js, .vbs) en adjuntos.


Control de acceso


Principio de mínimo privilegio (PoLP): los empleados no deben tener acceso de escritura a servidores críticos salvo necesidad justificada.
MFA (autenticación multifactor) para acceso a sistemas sensibles.
Revisión periódica de permisos.


Copias de seguridad — Regla 3-2-1


3 copias de los datos.
En 2 medios diferentes.
1 copia offline o en un entorno aislado (air-gap), inaccesible desde la red de producción.
Backups inmutables (WORM) cuando sea posible.


3.2 Controles Organizativos


Política de uso aceptable (AUP): procedimientos claros sobre manejo de correo y adjuntos.
Formación y concienciación: simulacros de phishing periódicos para empleados.
Gestión de parches: ciclo de parcheo definido para SO y aplicaciones.
Plan de respuesta a incidentes (IRP): documentado, probado y conocido por el equipo antes del incidente.



4. Detección (Detect)


Función NIST DE — Desarrollar e implementar actividades para identificar la ocurrencia de un evento de ciberseguridad.



4.1 Herramientas y Métodos de Detección Temprana

HerramientaFunciónLo que habría detectadoSIEM (p. ej. Splunk, Wazuh)Correlación de eventos de seguridadPatrones de acceso anómalos, lateral movementEDR (p. ej. CrowdStrike, SentinelOne)Análisis de comportamiento en endpointProceso de cifrado masivo iniciado por el adjuntoIDS/IPS (p. ej. Suricata, Snort)Inspección de tráfico de redComunicaciones C2 (command & control) del ransomwareHoneypots/HoneytokensSeñuelos en la redAcceso no autorizado a activos ficticios = alerta inmediataMonitorización de integridad de ficheros (FIM)Detección de cambios no autorizadosCifrado masivo de archivos en tiempo realAlertas de emailAnálisis de adjuntos en sandboxEjecución de payload antes de llegar al usuario

4.2 Protocolo de Alerta Temprana

Un protocolo efectivo habría seguido este flujo:

Email phishing recibido
        ↓
Sandboxing automático del adjunto
        ↓
¿Comportamiento malicioso? → SÍ → Bloqueo + alerta al SOC
        ↓ NO
Entrega al usuario
        ↓
Si el usuario lo ejecuta → EDR detecta cifrado → Alerta SOC
        ↓
SOC analiza → Aísla endpoint afectado → Inicia IRP

4.3 Indicadores de Compromiso (IoC) Típicos de Ransomware


Picos de CPU/disco inusuales en múltiples equipos simultáneamente.
Extensiones de archivo desconocidas apareciendo masivamente.
Tráfico de red hacia IPs externas desconocidas (C2).
Intentos de acceso a recursos compartidos de red desde endpoints.
Desactivación de servicios de backup o shadow copies.



5. Respuesta (Respond)


Función NIST RS — Desarrollar e implementar actividades para actuar ante un incidente de ciberseguridad detectado.



5.1 Plan de Respuesta al Incidente — Fases

Fase 1: Contención Inmediata (0–2 horas)


 Aislar los sistemas afectados de la red (desconexión física o lógica de switches/VLANs).
 No apagar los equipos cifrados — la memoria RAM puede contener evidencias forenses.
 Desconectar los sistemas de backup de la red para evitar mayor propagación.
 Revocar credenciales comprometidas o sospechosas.
 Notificar al equipo de respuesta a incidentes (IRT).


Fase 2: Análisis Forense (2–12 horas)


 Identificar el paciente cero (equipo donde se ejecutó el payload inicial).
 Determinar el alcance exacto del cifrado (qué sistemas, qué datos).
 Preservar evidencias: volcados de memoria, logs de SIEM/EDR, capturas de red.
 Identificar la familia de ransomware para buscar posibles decryptors en nomoreransom.org.
 Analizar el vector de entrada (cabecera del email, hash del adjunto, IoCs).


Fase 3: Erradicación (12–48 horas)


 Eliminar el malware de todos los sistemas afectados (reimagen si es necesario).
 Parchear la vulnerabilidad o configuración que permitió la ejecución.
 Bloquear IoCs en firewall, proxy y EDR (hashes, IPs, dominios C2).
 Restablecer contraseñas de todas las cuentas de dominio.


5.2 Roles y Responsabilidades

RolResponsabilidadIncident ManagerCoordinación general, toma de decisiones ejecutivasAnalista SOC / ForenseAnálisis técnico, identificación de IoCs, preservación de evidenciasSysadmin / ITAislamiento de sistemas, reimagen, restauraciónLegal / ComplianceEvaluación de obligaciones legales (notificación a AEPD si hay datos personales)Comunicaciones / RRPPComunicación interna y externa (clientes, proveedores, medios)DirecciónDecisión sobre pago de rescate (recomendación: NO pagar)

5.3 Comunicación

Interna:


Canal seguro fuera de la red comprometida (p. ej. móviles, Signal, email alternativo).
Briefings cada 4 horas al equipo directivo.
Registro cronológico de todas las acciones tomadas.


Externa:


Notificación a clientes afectados si se confirmó exfiltración de datos (obligación legal GDPR — plazo 72h a la AEPD).
Notificación a las autoridades (INCIBE-CERT, Policía Nacional / Guardia Civil si procede).
Declaración pública controlada por el equipo de comunicaciones.



⚠️ Sobre el pago del rescate: la recomendación unánime de organismos como CISA, INCIBE y FBI es no pagar. El pago no garantiza la recuperación de los datos, financia actividades criminales y puede convertir a TechCo en objetivo recurrente.




6. Recuperación (Recover)


Función NIST RC — Desarrollar e implementar actividades para restaurar capacidades o servicios que fueron deteriorados por un incidente.



6.1 Pasos de Restauración


Verificar que los sistemas están limpios antes de restaurar datos (no reimplantar sobre infraestructura comprometida).
Restaurar desde backups limpios — previamente verificados como no comprometidos.

Si los backups internos están cifrados: recurrir a backups offsite o cloud aislado.
Verificar integridad de los backups mediante hash antes de restaurar.



Priorizar sistemas críticos según BIA (Business Impact Analysis):

Prioridad 1: Base de datos de clientes y sistemas de facturación.
Prioridad 2: Servidor de archivos operacional.
Prioridad 3: Sistemas secundarios.



Pruebas de funcionamiento antes de reconectar a producción.
Monitorización intensiva durante las primeras 72h post-restauración.


6.2 Plan de Continuidad del Negocio (BCP) Durante la Recuperación

ServicioPlan de ContingenciaAtención al clienteRedirección a canales manuales / teléfonoOperaciones internasProcedimientos en papel para funciones críticasComunicacionesEmail alternativo y mensajería fuera de la red corporativaDatos de clientesRecuperación desde backup offsite / proveedor cloud secundario

6.3 Criterios de Vuelta a la Normalidad


Todos los sistemas críticos restaurados y verificados.
Vulnerabilidad inicial corregida (parcheo, segmentación, MFA activo).
Monitorización reforzada operativa.
Comunicación formal a stakeholders del cierre del incidente.
Informe post-incidente entregado a dirección.



7. Mejora Continua


NIST CSF — Lecciones Aprendidas



7.1 Evaluación Post-Incidente (Post-Mortem)

Realizar una reunión post-incidente dentro de los 7 días siguientes con todos los equipos implicados, documentando:


¿Qué salió bien?
¿Qué falló y por qué?
¿Qué controles habrían prevenido el incidente?
¿Se siguió el IRP? ¿Fue efectivo?


7.2 Métricas de Evaluación del Plan

MétricaObjetivoMTTD (Mean Time to Detect)< 1 hora desde inicio del cifradoMTTR (Mean Time to Respond)< 4 horas desde detecciónMTTC (Mean Time to Contain)< 2 horas desde respuestaRTO (Recovery Time Objective)Sistemas críticos restaurados en < 24hRPO (Recovery Point Objective)Pérdida de datos máxima: < 4 horas

7.3 Integración de Lecciones Aprendidas


Actualizar el IRP con los hallazgos del post-mortem.
Programar simulacros de respuesta a incidentes (tabletop exercises) cada 6 meses.
Revisar y actualizar la política de backups con la regla 3-2-1 + backups inmutables.
Implementar programa de concienciación en phishing con simulaciones trimestrales.
Revisar segmentación de red y accesos privilegiados anualmente.
Actualizar el análisis de riesgos (risk assessment) incorporando el nuevo vector conocido.



Referencias


NIST Cybersecurity Framework 2.0
NIST SP 800-61 Rev. 2 — Computer Security Incident Handling Guide
CISA Ransomware Guide
No More Ransom Project
INCIBE-CERT — Gestión de Incidentes



Informe generado con asistencia de Claude (Anthropic) como herramienta de apoyo académico.
