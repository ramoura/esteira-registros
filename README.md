# esteira-registros

Registro das execuções da esteira de agentes. Quem escreve aqui é o coordenador (`esteira-agentes/esteira`); não edite à mão.

```text
<produto>/<slug>/
  historia.md        foto da issue no início
  plan.md  tests.md  tasks.yaml  tasks/TASK-NNN.md
  results/TASK-NNN/result.md
  reviews/TASK-NNN/round-NN.md
  validation/        logs dos testes por onda e validacao.md (rota completa)
  decisoes.md        paradas e o que o dev respondeu
  estado.json        estado da execução (o `retomar` parte daqui)
  recibo.json        emitido no fim; o PR cita o sha256 dele
  pr.md              corpo do PR
  .transcricoes/     prompts, configs, logs e exports das sessões; fora do Git
```
