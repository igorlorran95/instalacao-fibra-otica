✅ Projeto: Instalação de Rede de Fibra Óptica
🎯 Objetivo:
Desenvolver um projeto de infraestrutura de rede óptica para uma empresa ou condomínio, com planejamento de rota, materiais necessários, topologia de rede e execução.

📁 Estrutura de Diretórios Sugerida:
bash
Copiar
Editar
fibra-optica-instalacao/
├── README.md
├── projeto/
│   ├── planta-baixa.pdf
│   ├── rota-fibra.kmz
│   ├── lista-materiais.xlsx
│   ├── cronograma.pdf
│   └── diagrama-topologia.png
├── documentos/
│   ├── ART.pdf
│   └── licenças.pdf
└── src/
    └── calculadora_atenuacao.py
📋 Etapas do Projeto
1. Levantamento de Requisitos
Quantidade de pontos a serem atendidos.

Distância total do trajeto da fibra.

Tipo de fibra (monomodo ou multimodo).

Localização geográfica (zona urbana, rural, subterrâneo, aéreo).

2. Planejamento
Definir rota da fibra (uso de Google Earth ou SIGs).

Calcular perda (atenuação) e orçar amplificadores se necessário.

Escolher topologia: ponto-a-ponto, anel, estrela, GPON, etc.

3. Materiais Necessários
Cabo de fibra óptica.

Conectores (SC/APC, SC/UPC, etc.).

Caixas de emenda, DIOs, splitters (em caso de FTTH).

Ferramentas: OTDR, clivador, máquina de fusão.

4. Execução
Lançamento do cabo (aéreo/subterrâneo).

Fusões e conectorizações.

Testes com OTDR e Power Meter.

5. Documentação
Diagrama da rede.

Planta baixa com rota da fibra.

ARTs (se aplicável).

Laudos de teste.

🔧 Exemplo de Script: Calculadora de Atenuação
Arquivo: src/calculadora_atenuacao.py

python
Copiar
Editar
def calcular_atenuacao(distancia_km, perda_conector=0.2, perda_emenda=0.1, num_conectores=2, num_emendas=4):
    perda_fibra = distancia_km * 0.35  # exemplo para fibra monomodo 1310nm
    perda_total = perda_fibra + (perda_conector * num_conectores) + (perda_emenda * num_emendas)
    return perda_total

if __name__ == "__main__":
    distancia = float(input("Distância (km): "))
    atenuacao = calcular_atenuacao(distancia)
    print(f"Atenuação estimada: {atenuacao:.2f} dB")
