

![cópia-banner-com logos](https://user-images.githubusercontent.com/124386955/217047565-a1d57d76-213f-4bda-ae65-3525348371dd.png)


##  1.2 Escolher Serviço 

*O frontend irá selecionar o serviço que deseja realizar, neste caso será alimentado o json com a informação: "cd_Classificacao":12*

## 1.3 Deseja Realizar Orçamento Estimado? 

*Após selecionar o tipo de atividade, terá um radio buton para escolher entre os tipos de orçamentos. Caso o projetista escolha Orçamento Estimado, será redirecionado a outro site*

*Caso o projetista escolha Orçamento Conexão, seguirá para a etapa 1.4*

##  1.4 Escolher entre Alterar Cadastro ou Cadastrar Iluminação. 

*Será perguntado se existe uma UC para faturamento, caso exista será efetuado a consulta no endpoint (/api/instalacao/numero/{numeroInstalacao}):*

![image](https://user-images.githubusercontent.com/124386955/236198093-138900b0-d84c-4622-bccd-140618ddb10c.png)


## 1.5 Solicitar Número do Projeto Aprovado 

 
*Nesta etapa de aprovação prévia de projeto será iniciado um protocolo, número de atividade e nota de serviço.*



## 1.6 Informar Dados da Instalação 

*Nesta etapa será necessário consultar o cep e número no endpoint (/api/instalação/endereço/{cep}/{numero}):*

*Também o número prévio da atividade da atividade no endpoint (/api/criarprojeto/consultardadosprojetoprevio?numeroAtividadeProjetoPrevio={numeroAtividadeProjetoPrevio}):*

 
![image](https://user-images.githubusercontent.com/124386955/236198436-79c9291c-1dba-44e5-b42d-c2cbff7ec259.png)

*Também iremos consultar o endpoint (/api/internal/getendereco/{cep})*

![image](https://user-images.githubusercontent.com/124386955/236198532-aa3baa32-70fd-4fd7-89c4-3d6790318857.png)




## 1.7 Informar Dados do Cliente Box Dados do Cliente 

*Iremos informar os dados do cliente, iniciando pelo endpoint (/api/parceironegocio/consultar/{documento}/{tipodocumento}) para validar o tipo de documento e se o mesmo está válido*

![image](https://user-images.githubusercontent.com/124386955/236198610-d3eb716e-e42c-4152-8900-4a45dc2c4bd8.png)

*Posteriormente iremos validar a atividade econômica no endpoint (/api/criarprojeto/consultaratividadeeconomica)*

![image](https://user-images.githubusercontent.com/124386955/236199126-fd471376-c87a-4d2d-ad45-90836bf73698.png)

*E na sequência sua natureza jurídica no endpoint (/api/criarprojeto/consultarnaturezajuridica)*

![image](https://user-images.githubusercontent.com/124386955/236199193-8ed181be-d6f3-4098-ab7a-d99a6cfb5e3b.png)





## 1.8 Informar Dados de Carga

*Nesta etapa será adicionado ao json os dados de carga.*


## 1.9 Confirmar Envio do Pedido 

*No momento de confirmar pedido será realizado post no endpoints (/api/criarProjeto/validarprojeto)*

*Depois iremos bater no endpoint (/api/criarprojeto)*

### Clique para Expandir Lista JSON
<details><summary>Expandir</summary>
<p>


```
{
    "Email_Profissional_Responsavel": "teste@teste.com",
	"cd_Uc": 140,
    "cd_Classificacao": 12,
    "ds_Titulo": "TESTE CRIAÇÃO PROJETO 12",
    "vl_Carga_Total_Projetada": 70,
    "cd_Classe": 1,
    "id_Subclasse": 1,
    "id_Finalidade_Uso": 1,
    "vl_carga_total_projetada": 800,
    "Dt_Ligacao_Prevista": "2023-12-16",
    "enderecoInstalacao": {        
        "nr_Cep": "49067170",
        "nm_Logradouro": "Travessa M",
        "nm_Bairro": "Porto D'Antas",
        "nm_Distrito": "ANTONIO PRADO",
        "nr_Imovel": "241",
        "uf": "RS",
        "ds_Referencia": "MURO ALTO",
        "ds_Localizacao": "MURO ALTO VERDE",
        "cd_municipio": 4300802
    },
    "enderecoCliente": {
        "nr_Cep": "49067170",
        "nm_Logradouro": "Travessa M",
        "nm_Bairro": "Porto D'Antas",
        "nm_Distrito": "Aracaju",
        "nr_Imovel": "241",
        "uf": "SE",
        "ds_Referencia": "MURO ALTO",
        "ds_Localizacao": "MURO ALTO VERDE"
    },
    "enderecoCorrespondencia": {
        "eIgualEnderecoInstalacao": true
    },
    "projetoInformacoesAdicionais": {
        "nr_Atividade_Analise_Previa": "109876354",
        "fg_altera_carga_consumo": true,
        "carga_atual": "200",
        "fg_Possui_Uc_Fatuaramento_Iluminacao": true,
        "altera_cad_ilumi_exist_ou_cad_nova_ilumi": "Cadastrar nova iluminação",
        "fg_Utilizar_Mesmo_Endereco_Uc_Faturamento": false,
        "fg_Neces_Ext_Da_Rede_Distri_Para_Conectar_Ilum": false,
        "fg_Autoriza_Entrega_Documento_Custo_Obra": true,
        "inscricaoEstadual": "445068647110"
    },
    "cliente": {
        "tipoPessoa": 2,
        "nomeCliente": "Benício",
        "sobrenomeCliente": "Lucca Santos",
        "cpf": "78913540142",
        "rg": "115751609",
        "dataNascimento": "03/01/1969",
        "telefone": "7936053116",
        "celular": "79994573865",
        "email": "benicio_santos@live.ca"
    },
    "contatoComercial": {
		"nome": "ANDRÉ",
		"sobrenome": "MUNIZ",
		"email": "andremuniz@gmail.com",
		"cpf": "210.497.288-40",
		"telefone": "(19) 3945-3652",
		"celular": "(19) 99352-4367"
	}
}


```

</p>
</details>

*Será mostrado uma tela de confirmação dos dados para o usuários, após a confirmação será realizado um post no endpoint ("/api/criarProjeto/validarprojeto")*


![image](https://user-images.githubusercontent.com/124386955/221869928-b5834552-fe45-4daa-8e5b-2883aff28dd4.png)

*Ao retornar status 200 será realizado um post no endpoint ("/api/criarprojeto".)*

![image](https://user-images.githubusercontent.com/124386955/221870023-a2cb7b12-2899-4dbb-8c57-e3da69a54a9f.png)



## 1.10 Anexar Arquivos 

*Nesta etapa devemos anexar os arquivos (/api/arquivos/salvararquivo) solicitados na EF, conforme os prints*


![image](https://user-images.githubusercontent.com/124386955/221870498-06a76ea4-e8ab-4295-ae35-8627d7d601e4.png)

![image](https://user-images.githubusercontent.com/124386955/221870531-76f0b79e-fea7-44e5-b06d-9a5c6c2e6936.png)

![image](https://user-images.githubusercontent.com/124386955/221870558-4dcf9996-16c4-48be-981a-156ec3f0fc05.png)

![image](https://user-images.githubusercontent.com/124386955/221870591-cfcf7f48-9ad7-4c8b-aacb-51eb7135d0fe.png)

![image](https://user-images.githubusercontent.com/124386955/221870618-4523a10c-e011-4339-941b-d05788e9715b.png)

![image](https://user-images.githubusercontent.com/124386955/221870700-5109a8a5-22ba-45cf-a49c-d33abf6b6889.png)

![image](https://user-images.githubusercontent.com/124386955/221870749-4272924b-19f6-4e96-a527-be6c74742384.png)

![image](https://user-images.githubusercontent.com/124386955/221870798-1be7e280-2925-430a-a827-5a9bd5f9d3fd.png)

*Após os arquivos serem anexados, deve-se finalizar o projeto no endpoint (api/finalizarprojeto?codigoProjeto={codigoprojeto})*


![image](https://user-images.githubusercontent.com/124386955/221870998-18e7eeaf-d39c-45b1-b3f1-27ff085f4807.png)




🔎
#### [ESPECIFICAÇÃO FUNCIONAL](https://everisgroup.sharepoint.com/sites/CPFL-ProjetoModernizaoPP/Documentos%20compartidos/Forms/AllItems.aspx?ct=1674129895118&or=Teams%2DHL&ga=1&noAuthRedirect=1&OR=Teams%2DHL&CT=1675966514137&clickparams=eyJBcHBOYW1lIjoiVGVhbXMtRGVza3RvcCIsIkFwcFZlcnNpb24iOiIyNy8yMzAxMDEwMDkxMyIsIkhhc0ZlZGVyYXRlZFVzZXIiOmZhbHNlfQ%3D%3D&id=%2Fsites%2FCPFL%2DProjetoModernizaoPP%2FDocumentos%20compartidos%2FGeneral%2F3%20%2D%20Execu%C3%A7%C3%A3o%2F1%20%2D%20Funcional%2F12%20%E2%80%93%20Ilumina%C3%A7%C3%A3o%20Interna%20de%20Condom%C3%ADnio%20ou%20Loteamento&viewid=2f393e46%2Dbc93%2D424d%2D81ed%2Da26e5ea5fd2c)
______________________________________________________________________________