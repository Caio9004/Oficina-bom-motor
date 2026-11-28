# Sistema Especialista — Oficina Mecânica Bom Motor

Sistema especialista de triagem de atendimento para oficina mecânica.
Disciplina: Programação de Sistemas Especialistas.

Repositório: https://github.com/Caio9004/oficina-bom-motor

O sistema faz perguntas sobre o veículo (motor, elétrica, freios, suspensão, alinhamento e ar-condicionado),
aplica 24 regras de diagnóstico (`if` explícitos) e indica o **setor da oficina**, a **urgência** e o
**diagnóstico provável**, além de explicar o raciocínio (por que/como cada regra disparou).

## Integrantes
- Integrante 1 — Caio Augusto Costeira Costa
- Integrante 2 — Myguel Polito de Carvalho
- Integrante 3 - Ana Beatriz Da Silva Pinto



## Estrutura
| Arquivo | Descrição |
|---|---|
| `oficina_json.py` | Programa principal (coleta de fatos, motor de inferência, explicação) |
| `base_conhecimento.json` | Base de conhecimento: textos das perguntas e dados de cada diagnóstico (setor, urgência, descrição) |

Os dois arquivos precisam ficar **na mesma pasta**.



## Como executar
```bash
git clone https://github.com/Caio9004/oficina-bom-motor.git
cd oficina-bom-motor
python oficina_json.py      # no Windows pode ser: py oficina_json.py
```

Responda `s`/`n` às perguntas sim/não, escolha uma opção nas perguntas categóricas
(fumaça: `nenhuma/preta/branca/azul`; ruído ao frear: `nenhum/agudo`) e digite números
nas perguntas numéricas (idade, quilometragem, km da última revisão).
No final, responda `s` para ver a explicação do raciocínio.

## Executar online (sem instalar nada)
Cole os dois arquivos em um compilador online que aceite múltiplos arquivos
(ex.: Replit, ou Google Colab enviando os arquivos) e rode `oficina_json.py`.

## Dicionário de Regras da Base de Conhecimento (24 Regras)

| Regra | Condições (Fatos) | Setor Encaminhado | Urgente |
|---|---|---|---|
| **#1** | Fumaça preta E perda de potência | Injeção Eletrônica | Não |
| **#2** | Fumaça branca E superaquecimento | Motor | Não |
| **#3** | Fumaça azul no escapamento | Motor | Não |
| **#4** | Luz de óleo acesa E ruído no motor | Mecânica Geral | **Sim** |
| **#5** | Dificuldade para ligar E bateria não fraca | Elétrica/Motor | Não |
| **#6** | Motor engasga E km > 60.000 E revisão > 10.000 km | Motor | Não |
| **#7** | Superaquecimento E sem fumaça | Motor | Não |
| **#8** | Dificuldade para ligar E faróis fracos | Elétrica | Não |
| **#9** | Painel apaga E faróis fracos | Elétrica | Não |
| **#10** | Luz de bateria acesa | Elétrica | Não |
| **#11** | Bateria fraca E idade do veículo > 3 anos | Elétrica | Não |
| **#12** | Dificuldade para ligar E bateria fraca E faróis normais | Elétrica | Não |
| **#13** | Ruído agudo ao frear | Freios | Não |
| **#14** | Pedal do freio fundo | Freios | **Sim** |
| **#15** | Carro puxa para o lado E vibra ao frear | Freios | Não |
| **#16** | Luz de freio acesa | Freios | Não |
| **#17** | Ruído agudo ao frear E sem vibração | Freios | Não |
| **#18** | Barulho ao passar em buracos | Suspensão | Não |
| **#19** | Carro balança nas curvas | Suspensão | Não |
| **#20** | Desgaste irregular do pneu E não puxa para o lado | Suspensão | Não |
| **#21** | Direção pesada | Suspensão/Pneus | Não |
| **#22** | Carro puxa para o lado E volante vibra na estrada | Alinhamento e Balanceamento | Não |
| **#23** | Desgaste irregular do pneu E puxa para o lado | Alinhamento e Balanceamento | Não |
| **#24** | Ar não gela E ar liga normalmente | Ar-condicionado | Não |

def fatos_base():
    """Retorna um dicionário padrão sem sintomas ativos."""
    return {
        "ruido_motor": False,
        "perda_potencia": False,
        "superaquecimento": False,
        "luz_oleo_acesa": False,
        "dificuldade_ligar": False,
        "motor_engasga": False,
        "bateria_fraca": False,
        "farol_fraco": False,
        "painel_apaga": False,
        "luz_bateria_acesa": False,
        "pedal_freio_fundo": False,
        "carro_puxa_lado": False,
        "vibracao_ao_frear": False,
        "luz_freio_acesa": False,
        "barulho_em_buracos": False,
        "carro_balanca_curva": False,
        "desgaste_irregular_pneu": False,
        "direcao_pesada": False,
        "ar_nao_gela": False,
        "ar_nao_liga": False,
        "vibracao_no_volante": False,
        "fumaca_escapamento": "nenhuma",
        "ruido_ao_frear": "nenhum",
        "idade_veiculo": 2,
        "quilometragem": 30000,
        "ultima_revisao_km": 5000,
    }


def rodar_testes():
    # Cenário 1: Caso urgente de lubrificação (Regra 4)
    cenario1 = fatos_base()
    cenario1["luz_oleo_acesa"] = True
    cenario1["ruido_motor"] = True
    res1 = executar_inferencia(cenario1)
    assert any(d["id"] == 4 and d["urgente"] for d in res1), "Falha na Regra 4"

    # Cenário 2: Problema na junta do cabeçote (Regra 2)
    cenario2 = fatos_base()
    cenario2["fumaca_escapamento"] = "branca"
    cenario2["superaquecimento"] = True
    res2 = executar_inferencia(cenario2)
    assert any(d["id"] == 2 and d["setor"] == "Motor" for d in res2), "Falha na Regra 2"

    # Cenário 3: Caso inconclusivo (nenhuma regra dispara)
    cenario3 = fatos_base()
    res3 = executar_inferencia(cenario3)
    assert len(res3) == 0, "Falha no tratamento de caso sem diagnóstico"
    assert "Não foi possível concluir" in explicar(res3)[0]

    print("Todos os cenários de teste passaram com sucesso!")


if __name__ == "__main__":
    rodar_testes()
