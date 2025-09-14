# Projeto1
🌍 Estrutura Global do Azure

Datacenters

São os locais físicos com servidores e infraestrutura.

Estão distribuídos em várias partes do mundo.

Regiões do Azure

Conjunto de datacenters interligados em uma área geográfica específica.

Exemplo: Brazil South (São Paulo), East US, West Europe.

Cada região tem pelo menos três zonas de disponibilidade (quando disponíveis).

Zonas de Disponibilidade (Availability Zones)

São datacenters independentes dentro da mesma região.

Protegem contra falhas locais (energia, rede, hardware).

Garantem alta disponibilidade (HA).

Pares de Regiões (Region Pairs)

Cada região do Azure é emparelhada com outra dentro do mesmo continente.

Exemplo: Brazil South é pareada com South Central US.

Isso ajuda em recuperação de desastres e continuidade de negócios.

Áreas Geográficas (Geographies)

Conjunto de duas ou mais regiões, respeitando requisitos legais e de residência de dados.

Exemplo: Geografia "Américas", "Europa", "Ásia-Pacífico".

Azure Global Network

Rede de fibra óptica própria da Microsoft que interliga todos os datacenters.

Reduz latência e aumenta a confiabilidade.

Azure Resource Manager (ARM)

A camada de gerenciamento do Azure.

Permite organizar recursos em grupos de recursos e aplicar políticas em escala global.
