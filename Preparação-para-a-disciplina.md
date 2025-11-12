## 💻 Material necessário

- É recomendado que os alunos tragam seus próprios laptops com todas as ferramentas necessárias já instaladas (veja instruções abaixo).

- Para participação efetiva em todas as atividades da disciplina, as instalações mínimas incluem os software **_Protégé_** (editor de ontologias), **_Visual Code Studio_** (VS Code, editor de texto) e o plug-in do **_PhenoScript_** (linguagem para descrições semânticas) para o **_VS Code_**.

- Adicionalmente, é necessária a instalação do **_Python_** (versão >= 3.0), que pode ser feita isoladamente ou por meio de um gerenciador, por exemplo o **_Anaconda_** (recomendado). Finalmente, é necessária também a instalação do pacote **_PhenoSpy_** para o **_Python_**.

---

## 🔎 Links para software e instruções para instalações

- **_Protégé_**: https://protege.stanford.edu/
- **_VS Code_**: https://code.visualstudio.com/
- **_Python (instalação direta)_**: https://www.python.org/downloads/
- **_Python (via Anaconda, recomendado)_**: https://www.anaconda.com/download
- **_PhenoScript (instalação simples, configurações opcionais não são necessárias)_**: https://github.com/sergeitarasov/PhenoScript/wiki/Configure-Phenoscript-VS-Code
- **_PhenoSpy_**: https://github.com/sergeitarasov/PhenoScript/wiki/Install-Phenospy

### 🐍 Criando um ambiente Conda no VS Code

Se você optar por usar o **Anaconda**, siga os passos abaixo para configurar seu ambiente diretamente no **VS Code**:

1. **Abra o terminal do VS Code**

   - No menu superior, vá em:  
     `View` → `Terminal`  
   - Isso abrirá um terminal integrado (onde o Conda já deve estar disponível, se instalado corretamente).

2. **Crie um novo ambiente Conda**

   ```bash
   conda create -n phenobees python=3.10
   ```

> ⚠️ Substitua `phenobees` pelo nome que desejar para seu ambiente. Antes de especificar a versão do Python à ser instalada com o novo ambiente, verifique qual a versão estável mais recente disponível.

3. **Ative o ambiente**

   ```bash
   conda activate phenobees
   ```

4. **Instale os pacotes necessários**

   - Instale o pacote principal do curso.

   ```bash
   pip install phenospy
   ```

5. **Conecte o VSCode ao ambiente**

   - No VS Code, pressione `Ctrl + Shift + P` (ou `Cmd + Shift + P` no macOS)
   - Digite: `Python: Select Interpreter`.
   - Escolha o ambiente `phenobees` criado.

6. **Verifique se está tudo funcionando**

   - No terminal ativo, rode:

   ```bash
   python -m phenospy --help
   ```
   - Se o comando responder, o ambiente está pronto!

> 💡 Dica: Sempre que abrir o VS Code para o curso, lembre-se de ativar o ambiente com `conda activate phenobees` antes de executar scripts Python.

---

## 📁 Repositórios para ontologias
- É sugerido que os alunos verifiquem algumas ontologias que utilizaremos ao longo das atividades práticas, por exemplo, [UBERON](https://www.ebi.ac.uk/ols4/ontologies/uberon) (_Uber-anatomy ontology_), [AISM]() (_Ontology for the Anatomy of the Insect SkeletoMuscular system_), [BSPO](https://www.ebi.ac.uk/ols4/ontologies/bspo) (_Biological Spatial Ontology_), [PATO](https://www.ebi.ac.uk/ols4/ontologies/pato) (_Phenotype And Trait Ontology_), etc.
- No entanto, não é necessário (e nem esperado) que se tenham conhecimentos prévios em nenhuma das áreas de conhecimentos representadas por essas ontologias.
- O objetivo é apenas que os alunos se familiarizarem com a ideia geral de como as ontologias estão organizadas nesses repositórios, como verificar definições de termos e relações entre termos, a taxonomia de classes e subclasses, etc.
- Por exemplo, no repositório e visualizador online de ontologias OLS ([Ontology Lookup Service](https://www.ebi.ac.uk/ols4/)), ao escolhermos a ontologia [AISM](https://www.ebi.ac.uk/ols4/ontologies/aism) é possível verificar as definições de diferentes classes na aba "**_Classes_**"; ao selecionar uma classe de interesse, por exemplo "**_insect leg_**", tipo de visualização, por exemplo "**_Graph_**", e tipo de propriedade, por exemplo "**_subClassOf_**", é possível verificar que essa classe é uma subclasse de "_insect appendage_" e que "_fore leg_", "_mid leg_" e "_hing leg_" são subclasses de "_insect leg_". 

 
