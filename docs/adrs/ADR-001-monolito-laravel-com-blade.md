# ADR-001: Monólito Laravel com Blade

- Status: Accepted
- Data: 2019-04-02

## Contexto
O MVP precisava atender três clínicas em três meses. A ata registra que o time dominava PHP e Laravel e que as telas eram formulários e listagens.

## Opções consideradas
- Laravel monolítico com telas Blade no servidor.
- Node com SPA React, descartado por falta de experiência do time e prazo curto.

## Decisão
Construir o produto como aplicação Laravel monolítica com interface renderizada em Blade. O código atual mantém Laravel e Blade, embora a versão tenha evoluído.

## Consequências
### Positivas
- Reuso da experiência existente e entrega dentro do prazo do MVP.
- Um projeto e fluxo de interface server-side.
### Negativas
- Interface e aplicação estão acopladas ao ciclo de entrega do monólito.
- A ata cogitava reavaliar se surgisse app ou interface mais rica; isso não prova que a decisão foi revista para o painel.

## Evidências
- Commit `c5c258b` — `composer.json`, projeto inicial Laravel.
- Commit `92b00f0` — remoção do frontend do skeleton em favor de Blade.
- `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção “Stack e forma de construir o sistema”.
- Estado atual: `composer.json`, `routes/web.php`, `resources/views/`.
