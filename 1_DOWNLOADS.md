## 1. Obtenção e Processamento de Dados
* Download dos genomas completos (fasta) e anotação (gff) do NCBI
  * **Candidatus Liberibacter** (asiaticus, americanus, africanus, solanacearum, etc).
  * Para sequências pequenas e quantidades manejáveis, o download manual é viável e permite que você inspecione os dados visualmente antes de baixar, mas quando são muitas referências, é recomendado realizar por linha de comando (CLI).
  * Recomendo se acostumar a usar o cluster para comandos CLI, mas essas etapas menos exaustivas são possíveis no computador pessoal.
---

### Opção A: Via Navegador Web no Windows (Busca Manual)
1. **Acesso ao NCBI:** Acesse o site oficial do [NCBI Datasets Genome](https://www.ncbi.nlm.nih.gov/datasets/genome/).
2. **Busca:** No menu dropdown ao lado da barra de pesquisa, mude a categoria de **"All Databases"** para **"Assembly"** ou **"Genome"** ou **"Chromosome"**.
    * Anote assembly accessions (GCF_* ou GCA_*), tamanhos (~1.1-1.3 Mb), GC% (~31-36%) e fontes.
3. **Termo de Pesquisa:** Digite `"Candidatus Liberibacter"` e pressione Enter. Você pode refinar a busca adicionando a espécie exata, por exemplo, `"Candidatus Liberibacter asiaticus"`.
4. **Filtros e Seleção:** Na página de resultados, você verá a lista de genomas disponíveis. Genomas de referência geralmente são filtrados por "RefSeq" e "Complete Genome".
5. **Download dos Arquivos:**
   * Selecione as caixas de seleção dos genomas (nesse caso devem ser pequenos, <2MB) que deseja baixar.
   * Clique no botão **"Download"**.
   * Escolha o formato dos arquivos (.fasta contendo a sequência do DNA e .gff contendo a anotação prévia dos genes, quando disponível).
     ** Também pode baixar o "Data Package" em .zip contendo tudo.
---

### Opção B: Via Linha de Comando no Linux/WSL (Recomendado)
1. No cluster, geralmente as operações são realizadas utilizando o conda (ou miniconda) que fornecem a interface para utilizar as ferramentas necessárias (ncbi-genome-download ou ncbi-entrez-direct).
  * Utilize o comando `module avail` ou diretamente `module avail conda` para confirmar a versão disponível
2. É sempre recomendado criar "ambientes (env)" para utilizar processos, para "encapsular" os pacotes necessários
```bash
conda create -n liberibacter_env
conda activate liberibacter_env
conda install -c bioconda ncbi-genome-download entrez-direct seqkit
```
  * Sempre que for utilizar o ambiente é necessário ativar "conda activate ..." e depois é recomendado desativar "conda deactivate ..."
3. Busque os taxons:
```bash
datasets summary genome taxon "Candidatus Liberibacter" --annotated --assembly-level complete`
```
  * Isso irá listar todos os genomas anotados/completos de *Liberibacter* spp., anotando taxids ou accessions
4. Download diretamente pelo [NCBI datasets (recomendado)](https://www.ncbi.nlm.nih.gov/datasets/docs/v2/how-tos/genomes/download-genome/):
    ```bash
    datasets download genome taxon "Candidatus Liberibacter" --include gff3,rna,cds,protein,genome,seq-report,annotation,protein --filename liberibacter_data.zip
    ```
  * Isso criará um pacote ZIP contendo todos os genomas FASTA e GFF para o gênero, além de um arquivo estruturado de relatório (`seq-report`) que já serve como sua tabela de metadados completa, recomendo tabelar todos os metadados para organização e referência posterior.
  * Na linha de comando foi incluido "filename", CUIDADO! se for baixar mais de uma sequência lembre-se de renomear cada uma (se não ele vai substituir)
  * Para espécies específicas:
  ```bash
  datasets download genome taxon "Candidatus Liberibacter asiaticus" --filename clas.zip`
  ```
---

### Processamento e Qualidade dos Dados
1. **Tabelamento de Metadados (Manual):** Crie uma planilha (Excel) e anote manualmente os dados de cada genoma baixado:
   * Espécie/Cepa (ex: *Ca. L. asiaticus* Psy62).
   * Código de Acesso (Accession Number, ex: NC_012985).
   * Tamanho do genoma.
   * Número de contigs.
   * Número de genes.
   * Fonte (RefSeq ou GenBank) e nível de montagem (Completo, Scaffold, Contig).
   * Referência bibliográfica quando disponível
   * Certifique-se de que a sua tabela final relacione o nome do arquivo limpo pelo `SeqKit` com o código de acesso original, a espécie, e se ele possui um arquivo `.gff` correspondente. Isso garantirá rastreabilidade para os próximos passos de pangenômica e busca de efetores.
     * O [**SeqKit**](https://bioinf.shenwei.me/seqkit/) é utilizado para avaliar a qualidade dos genomas (N50), filtrar contigs curtos (sequências pequenas - ruídos), e padronizar os headers dos arquivos para compatibilidade posterior (recomendado principalmente se você utilizar genomas em "contigs" incompletos).
     * Gera um arquivo para cada arquivo fasta com seqs, total len, min/max len, N50, GC%.
     * Utilize através do conda, caso não seja possível instalar diretamente (conda install seqkit) será necessário instalar manualmente.
     ```bash
     seqkit stats *.fasta
     seqkit stats *.fasta -T > genome_stats.tsv
     ```
     * As duas linhas de comando devem funcionar. Atente-se para a extensão dos arquivos, pode ser que eles venham em .fasta ou em .fna, ou variantes.
