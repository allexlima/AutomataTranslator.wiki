##Representação dos Autômatos

Os autômatos são representados no modelo JSON, o usuário poderá entrar com um autômato em JSON ou ainda com um arquivo JFLAP(.jff), que será traduzido para JSON. Na interface gráfica da aplicação, existem duas caixas de texto, uma destinada para a entrada do autômato finito não determinístico, e outra para o resultado da conversão, que será um autômato finito determinístico. Tando o **AFD** como o **AFN** seguirão um modelo JSON:

```
{
	"$schema": "http://json-schema.org/draft-04/schema#",
	"additionalProperties": false,
	"title": "AutomataTranslator Struct - JFLAP template based by Allex Lima <https://github.com/allexlima>",
	"description": "Nondeterministic and Deterministic finite automata representation",
	"type": "object",
	"properties": {
		"structure": {
			"type": "object",
			"properties": {
				"type": {
					"enum": ["AFN", "AFD", "fa"]
				},
				"automaton": {
					"type": "object",
					"properties": {
						"state": {
							"type": "array",
							"items": {
								"type": "object",
								"properties": {
									"@id": { "type": "integer"},
									"@name": {"type": "string"},
									"label": {"type": "string"},
									"x": {"type": "integer"},
									"y": {"type": "integer"},
									"initial": {"type": ["boolean", "null"]},
									"final": {"type": ["boolean", "null"]}
								},
								"required": ["@id", "@name"]
							},
							"minItems": 1
						},
						"transition": {
							"type": "array",
							"items": {
								"type": "object",
								"properties": {
									"from": {"type": "integer"},
									"read": {"type": ["string", "integer", "null"]},
									"to": {"type": "integer"}
								},
								"required": ["from", "read", "to"]
							},
							"minItems": 1
						}
					},
					"required": ["state", "transition"]
				}
			},
			"required": ["type", "automaton"]
		}
	},
	"required": [
		"structure"
	]
}
```

Ao abrir a opção *Arquivo*, localizada na barra de menu superior, o usuário visualiza o elemento *Abrir*. Essa opção permite importar um arquivo padrão da aplicação (JSON) que contenha um autômato representado como no modelo padrão representado acima.


![Imagem da Tela Inicial](https://github.com/allexlima/AutomataTranslator/blob/master/screenshots/at_tela_inicial.png)
