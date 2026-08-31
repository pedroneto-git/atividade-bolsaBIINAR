# atividade-bolsaBIINAR
Repositorio referente a atividade da bolsa BIINAR da semana n2
import pandas as pd
planilhactremec = pd.read_excel("/content/drive/MyDrive/DADOS CETREMEC.xlsx")

print(planilhactremec)
     ID      SIAPE                              NOME_SERVIDOR  \
0      1  3411921.0                      Arthur Lima de Morais   
1      2  1554021.0                 Ricardo dos Santos Barbosa   
2      3  1342553.0                   Paulo Ronaldo dos Santos   
3      4    40460.0                     Hélio Barbosa da Silva   
4      5  1278423.0                     Leonardo Gomes Miranda   
..   ...        ...                                        ...   
212  215        NaN                       STELA DE SOUSA RAMOS   
213  216        NaN               VANESSA REIS DE SOUSA AGUIAR   
214  217  1276385.0  DALVA SILVIAN RIBEIRO DE OLIVEIRA E SILVA   
215  218  3273908.0              FABIANA SOARES HIGINO DE LIMA   
216  219  1437038.0   Theresa Catharina Campelo de Melo Amorim   

    SECRETARIA_DE_LOTACAO UNIDADE_ORGANIZACIONAL UNIDADE_DEMANDANTE  \
0                      SE                    SGA           SGA/CGLC   
1                      SE                    SGA           SGA/CGLC   
2                      SE                    SGA           SGA/CGLC   
3                      SE                    SGA           SGA/CGLC   
4                      SE                    SGA           SGA/CGLC   
..                    ...                    ...                ...   
212    Ampla concorrência     Ampla concorrência           CETREMEC   
213              Cortesia               Cortesia           CETREMEC   
214                    GM                    NaN             Conjur   
215                    GM                    NaN             Conjur   
216                    GM                    NaN             Conjur   

                               ACAO_DE_DESENVOLVIMENTO  \
0    20º Congresso Brasileiro de Pregoeiros e Agent...   
1    20º Congresso Brasileiro de Pregoeiros e Agent...   
2    20º Congresso Brasileiro de Pregoeiros e Agent...   
3    20º Congresso Brasileiro de Pregoeiros e Agent...   
4    20º Congresso Brasileiro de Pregoeiros e Agent...   
..                                                 ...   
212  ESPECIALIZAÇÃO EM POLÍTICAS PÚBLICAS E TECNOLO...   
213  ESPECIALIZAÇÃO EM POLÍTICAS PÚBLICAS E TECNOLO...   
214  INTELIGÊNCIA ARTIFICIAL, GESTÃO PÚBLICA E COOP...   
215  INTELIGÊNCIA ARTIFICIAL, GESTÃO PÚBLICA E COOP...   
216  Tutela jurisdicional e solução de conflitos em...   

                 TIPO_DE_ACAO CLASSIFICACAO_INT_EXT  \
0                  Seminários               Externo   
1                  Seminários               Externo   
2                  Seminários               Externo   
3                  Seminários               Externo   
4                  Seminários               Externo   
..                        ...                   ...   
212  Pós-graduação lato sensu               Externo   
213  Pós-graduação lato sensu               Externo   
214                Seminários               Externo   
215                Seminários               Externo   
216                Seminários               Externo   

                     OBJETIVO_ESTRATEGICO_MEC  ... MES_PAGAMENTO  \
0    Desenvolver e valorizar pessoase equipes  ...         Abril   
1    Desenvolver e valorizar pessoase equipes  ...         Abril   
2    Desenvolver e valorizar pessoase equipes  ...         Abril   
3    Desenvolver e valorizar pessoase equipes  ...         Abril   
4    Desenvolver e valorizar pessoase equipes  ...         Abril   
..                                        ...  ...           ...   
212                                       NaN  ...           NaN   
213                                       NaN  ...           NaN   
214                                       NaN  ...           NaN   
215                                       NaN  ...           NaN   
216                                       NaN  ...           NaN   

    TIPO_DE_CUSTEIO INSTRUMENTO_DESPESA    NOTA_DE_EMPENHO_CREDITO  \
0          Com ônus                Inex               2025NE000199   
1          Com ônus                Inex               2025NE000199   
2          Com ônus                Inex               2025NE000199   
3          Com ônus                Inex               2025NE000199   
4          Com ônus                Inex               2025NE000199   
..              ...                 ...                        ...   
212        Com ônus                 TED  2023NE004604_2023NE004618   
213        Com ônus                 TED  2023NE004604_2023NE004618   
214        com ônus                Inex                        NaN   
215        com ônus                Inex                        NaN   
216        com ônus                Inex                        NaN   

    VALOR_EMPENHADO VALOR_PAGO_POR_ALUNO RELATORIO CERTIFICADO      STATUS  \
0           30900.0               6980.0       Sim         Sim  Concluinte   
1           30900.0               6980.0       Sim         Sim  Concluinte   
2           30900.0               6980.0       Sim         Sim  Concluinte   
3           30900.0               6980.0       Sim         Sim  Concluinte   
4           30900.0               6980.0       Sim         Sim  Concluinte   
..              ...                  ...       ...         ...         ...   
212        933240.0              93324.0       NaN         NaN    Cursando   
213        933240.0              93324.0       NaN         NaN    Cursando   
214             NaN                  NaN       NaN         NaN  Concluinte   
215             NaN                  NaN       NaN         NaN  Concluinte   
216             NaN                  NaN       NaN         NaN  Concluinte   

     CPF  

     erro 404
0    NaN  
1    NaN  
2    NaN  
3    NaN  
4    NaN  
..   ...  

erro 404
212  NaN  
213  NaN  
214  NaN  
215  NaN  
216  NaN  

[217 rows x 38 columns]
