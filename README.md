# CEO
responsavel por gerenciar meu negocio, enviando tarefas aos demais agentes
class AgenteCEO:
    def __init__(self, Camilly Correia):
        self.Camilly-correia = Camilly-correia

    def analisar_negocio(self, faturamento, custos, clientes):
        lucro = faturamento - custos

        print(f"\n📊 Análise da empresa: {self.nome_empresa}")
        print(f"Faturamento: R${faturamento}")
        print(f"Custos: R${custos}")
        print(f"Lucro: R${lucro}")
        print(f"Clientes: {clientes}")

        self.tomar_decisao(lucro, clientes)

    def tomar_decisao(self, lucro, clientes):
        print("\n🤖 Decisão do CEO:")

        if lucro < 0:
            print("- ⚠️ Prejuízo detectado! Corte custos imediatamente.")
        elif lucro < 500:
            print("- 💡 Lucro baixo. Tente aumentar preços ou vender mais.")
        else:
            print("- 🚀 Negócio saudável! Hora de crescer.")

        if clientes < 10:
            print("- 📢 Poucos clientes. Invista em divulgação.")
        elif clientes < 30:
            print("- 👍 Base ok, mas pode melhorar marketing.")
        else:
            print("- 🔥 Boa quantidade de clientes. Foque em fidelização.")

        print("- 📈 Pense em novas estratégias e expansão.\n")


# 🔥 Exemplo de uso
agente = AgenteCEO("Lash Camilly Correia")
agente.analisar_negocio(
    faturamento=300,
    custos=150,
    clientes=8
)
