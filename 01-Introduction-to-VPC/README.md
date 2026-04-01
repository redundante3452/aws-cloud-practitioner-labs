# Lab 01: Introduction to Amazon Virtual Private Cloud (VPC)

## Objetivo
Crear una VPC básica utilizando el VPC Wizard, configurar subredes públicas y privadas, Internet Gateway y tabla de rutas.

## Lo que aprendí
- Una **VPC** es una red virtual aislada en AWS (mi propio "data center" en la nube).
- Diferencia entre **subred pública** y **subred privada**.
- El **Internet Gateway** permite que el tráfico salga a internet.
- La **Tabla de Rutas** es como un GPS: indica por dónde debe salir el tráfico (ej. 0.0.0.0/0 → Internet Gateway).
- **Security Groups** actúan como firewall a nivel de instancia.
- Cómo asociar subredes a tablas de rutas.

## Pasos realizados
1. Creé una VPC con CIDR 10.0.0.0/16 usando el VPC Wizard.
2. Configuré una subred pública y una privada.
3. Adjunté un Internet Gateway.
4. Modifiqué la route table para permitir acceso a internet desde la subred pública.
5. Verifiqué la configuración.

## Capturas de pantalla
![VPC Creada](screenshots/image.png)
![Subredes](screenshots/image%20copy.png)
![Internet Gateway](screenshots/image%20copy%202.png)
![Route Table](screenshots/image%20copy%203.png)

## Aplicación en la vida real
La VPC es la base de casi toda la infraestructura en AWS. Permite aislar recursos, controlar el tráfico y mejorar la seguridad.

**Fecha:** Abril 2026  
**Certificación en progreso:** AWS Certified Cloud Practitioner (CLF-C02)
