# TODO: Master Chief Edge

Lista viva de **features** a implementar, por categoria. Cada item tem uma descrição curta de como vai funcionar.
Ao concluir, apague o item (o histórico é o git) e registre a entrega no `docs/log.md`. Bugs e pendências técnicas
ficam no topo do log, não aqui.

Legenda: `[ ]` a fazer · `[~]` começado (já existe algo no código) · **Decidir:** escolha antes de implementar.

---

## Armas

Padrão: assinatura `(jogador, game, **kwargs)`, ganho em `aplicar_nivel`, perfil em `weapon_data.py` com `NOME_ASSET`,
`ArmaInfo` em `ARMAS_REGISTRO` e conta do `min_val` batendo (`validar_armas`).

### [ ] Lança-chamas
_Descrição: (a preencher)_

### [ ] Gravity Hammer
_Descrição: (a preencher)_

---

## Bosses

Padrão: herda de `BossBase`, registro em `PHASE_BOSSES`, `BOSS_CLASSES` e `CRONOGRAMA_BOSSES`
(`systems/spawner/spawner_bosses.py`), `imunidades_status = IMUNIDADES_CHEFE`, todo `while` de rotina com `yield`,
números em `config.py`. Plano geral em `docs/plano_bosses.md`.

### [ ] Truth
_Descrição: (a preencher)_

### [~] Guardian
Hoje: fase 10, kit mínimo.
_Descrição: (a preencher)_

### [ ] Cortana
Já existe a Cortana **companheira** (`feats/buddies/cortana.py`): o boss precisa de chave e classe próprias.
_Descrição: (a preencher)_

### [~] Escharum
Hoje: fase 12, kit antigo do Tartarus.
_Descrição: (a preencher)_

### [~] Atriox
Hoje: fase 14, kit antigo do Tartarus.
_Descrição: (a preencher)_

---

## Skins
_(vazio)_

---

## Skills
_(vazio)_

---

## Veículos

Base: `Vehicle(Companheiro)` em `source/feats/vehicles/vehicles.py`; entram no level-up como arma (`ArmaInfo` em
`systems/levelup/constants.py`), stats em `VEHICLES_DATA` (`data/weapon_data.py`). Entrar e sair com V.

### [~] Warthog (deixar funcional)
Hoje: `VehicleWarhog` (chave `warhog`) com BurstRifle e atropelamento.
_Descrição: (a preencher)_

### [~] Pelican (deixar funcional)
Hoje: placeholder desenhado com HeavyBurst.
_Descrição: (a preencher)_

### [ ] Ghost
_Descrição: (a preencher)_

### [ ] Wraith
_Descrição: (a preencher)_

---

## Companheiros
_(vazio)_

## Inimigos
_(vazio)_

## Mapas
_(vazio)_

## HUD e interface
_(vazio)_

## Efeitos (VFX) e áudio
_(vazio)_

## Sistemas
_(vazio)_
