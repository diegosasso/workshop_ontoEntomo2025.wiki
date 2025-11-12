## 📝 Ensaio/Dissertação (avaliação)
**Com base nas leituras sugeridas (_Deans et al. 2015_ e _Thessen et al. 2020_) e nas aulas teóricas da disciplina, produza um curto texto em Word (_Times New Roman, fonte 12, espaçamento 1.5, máximo 500 palavras_) versando sobre os seguintes tópicos:**
- **1.** Introduza brevemente sua linha de pesquisa e interesses acadêmicos.
- **2.** Mencione se já teve algum contato prévio com os tópicos de ontologias, grafos de conhecimento ou outros temas relacionados no estudo da Biodiversidade. Quais eram suas expectativas sobre esses temas antes da disciplina? Suas expectativas permaneceram as mesmas?
- **3.** Discorra sobre como ontologias e outras ferramentas similares poderiam ser utilizadas em sua área de pesquisa. Existem novas perguntas científicas que poderiam ser feitas (e respondidas) com o uso de ontologias e grafos de conhecimento?
- **4.** Em sua opinião, quais seriam os principais desafios para a adoção em larga escala de ontologias e outras ferramentas similares entre pesquisadores em diferentes áreas da Biodiversidade?

---

## ✏️ **Atividade 1 - Construção de ontologias utilizando Protégé**
- Short description

---

## ✏️ **Atividade 2 - Representação de fenótipos utilizando Phenoscript**
- Nesta atividade prática utilizaremos a linguagem PhenoScript no editor de texto VS Code para descrever fenótipos de organismos hipotéticos. PhenoScript é baseada na sintaxe de "entidade-qualidade" (EQ) na qual fenótipos de organismos são descritos utilizando-se dois componentes: (1) uma entidade anatômica (E), por exemplo, "antena"; (2) algum descritor de qualidade fenotípica (Q), por exemplo, "alongada". Os componentes (1) e (2) são termos referindo a classes obtidas de ontologias específicas, por exemplo, uma ontologia que modela conhecimentos sobre a anatomia de animais ([UBERON]()) e outra que modela conhecimentos sobre qualidades fenotípicas ([PATO]()). Os componentes (1) e (2) são conectados por algum tipo de relação/propriedade, por exemplo, "has_characteristic"; diferentes relações/propriedades são também definidas em ontologias específicas ([RO]()). PhenoScript, no entanto, nos permite também fazer outros tipos de declarações sobre a anatomia dos organismos. O mesmo tipo de raciocínio usado na sintaxe EQ pode ser também aplicado para descrever que duas entidades anatômicas são relacionadas, por exemplo, que "antena" é parte ("part_of") da "cabeça". Diferentes tipos de relações/propriedades possuem diferentes definições lógicas e frequentemente podem ser usados apenas para conectar certos tipos de entidades. No primeiro exemplo, "has_characteristic" nos permite conectar uma entidade anatômica (E) e uma qualidade fenotípica (Q). No segundo exemplo, "part_of" (ou o seu inverso, "has_part") nos permite conectar duas entidades anatômicas. A linguagem PhenoScript nos permite também modelar relações mais complexas envolvendo múltiplas entidades anatômicas, qualidades, ou ainda descrever fenótipos envolvendo medidas absolutas ou relativas de variáveis contínuas (e.g., comprimento, largura). Para mais detalhes consulte o wiki do [PhenoScript]().
- Para esta atividade, vocês poderão escolher uma das três opções de sets de organismos hipotéticos para serem descritos. Os arquivos necessários para a atividade estão disponíveis [aqui](). Informações adicionais serão dadas no dia da aula.

