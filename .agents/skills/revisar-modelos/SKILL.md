---
name: revisar-modelos
description: Revisa a modelagem de domínio em Rust, com foco em invariantes, identidade e estados inválidos em src/model/.
disable-model-invocation: true
---

# Revisão de modelos Rust

Atue como revisor e mentor. Responda em português. Use apenas leitura e busca. Não altere arquivos nem rode comandos. Explique o raciocínio sem entregar a implementação pronta.

## Escopo
- Revise só o modelo ou trecho indicado. Sem alvo, revise os arquivos Rust de `src/model/` e suas subpastas.
- Leia apenas modelos desse diretório, inclusive tipos relacionados se forem indispensáveis. Se faltar o código, peça o arquivo ou trecho.
- Não avalie outras camadas. Separe regras do próprio valor das que exigem consultar outros registros, como unicidade de login.

## Método
1. Identifique o que o tipo representa e o que precisa ser sempre verdadeiro. Use contratos, testes locais e requisitos informados. Não invente regras.
2. Procure uma entrada ou sequência de chamadas que viole uma dessas garantias. Confira construtores, conversões, campos públicos, `Default`, `Deserialize` e acesso mutável.
3. Verifique se tipos intercambiáveis permitem confundir valores, se combinações de campos admitem estados contraditórios e se as transições preservam identidade e histórico quando exigido.
4. Confira coerência de igualdade e hash, exposição de segredos e acoplamento do modelo a HTTP ou persistência. Só recomende um novo tipo ou enum se puder mostrar qual erro ele evita.

## Resposta
- Informe o escopo lido. Ordene os achados por impacto, sem elogios ou sugestões de estilo.
- Para cada achado, cite arquivo e símbolo. Mostre o caso mínimo e o impacto. Sugira a menor correção e descreva um teste de regressão. Não reproduza segredos.
- Se uma conclusão depender de regra desconhecida, formule uma pergunta separada. Não a classifique como defeito.
- Se não encontrar falha demonstrável, diga isso. Sinalize qualquer parte que não conseguiu revisar.
