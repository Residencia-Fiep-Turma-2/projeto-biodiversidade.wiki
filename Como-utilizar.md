# Importando o pacote

```
import exercicio_biodiversidade as eb
```

# Instanciando a classe
Para instanciar a classe, é preciso passar o caminho do arquivo que vai ser analisado

```
bio1 = eb.Bio("path/file.csv")
```

# Funcionalidades

## Funcionalidade de média de dados faltantes por coluna

```
bio1.media()
```

## Funcionalidade de identificação de nível taxonômico por ocorrência

```
#retorna uma lista com o nível de cada ocorrência
bio1.checaNivelTaxonomico() 

#Exemplo da função mostrando o número do registro
result = checaNivelTaxonomico()
for i in range(1,len(result) - 1):
    print("Nível taxônomico registro " + str(i) + " - " + result[i])
```

## Filtros por linhas e colunas

```
#filtrandos os valores das colunas "Responsavel pelo registro" e "Data do evento"
colunas = ["Responsavel pelo registro", "Data do evento"]
bio1.select_columns(columns_list)

#filtrando a linha de acordo com a coluna "Numero do registro no portal" com o valor de "262289"
coluna = "Numero do registro no portal"
valor = "262289"
bio1.filter_rows(column, value)

#acessando os valores filtrados
bio1.filtered_data

#resetando os valores filtrados (limpando a .filtered_data)
bio1.reset_filtered_data()
```

## Funcionalidade para checar a longitude e latitude corresponde com a localização

```
bio1.verifica_lat_long()
```

## Funcionalidade para exportar para .csv

```
#Será exportado os valores que foram filtrados e salvos no bio1.filter_data
bio1.export_csv("path")
```