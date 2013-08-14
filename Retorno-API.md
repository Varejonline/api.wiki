###Códigos

* **0:** Operação realizada com sucesso.
* **3:** Objeto nulo.
* **42:** Objeto já existe.

* **3:** Nacional, mercadoria ou bem com Conteúdo de Importação superior a 40% (quarenta por cento).
* **4:** Nacional, cuja produção tenha sido feita em conformidade com os processos produtivos básicos de que tratam o Decreto-Lei nº 288/67, e as Leis nº 8.248/91, 8.387/91, 10.176/01 e 11 . 4 8 4 / 0 7.
* **5:** Nacional, mercadoria ou bem com Conteúdo de Importação inferior ou igual a 40% (quarenta por cento).
* **6:** Estrangeira - Importação direta, sem similar nacional, constante em lista de Resolução CAMEX.
* **7:** Estrangeira - Adquirida no mercado interno, sem similar nacional, constante em lista de Resolução CAMEX.


	public static final Long CODIGO_SUCESSO = 0L;
	public static final Long OBJETO_NULO = 3L;
	public static final Long CODIGO_ERRO_SOLICITAR_PUT = 42L;
	
	public static final Long PRODUTO_SEM_DESCRICAO = 10L;
	public static final Long PRODUTO_SEM_CATEGORIA = 11L;
	public static final Long PRODUTO_SEM_NCM = 12L;
	public static final Long PRODUTO_NCM_INVALIDO = 13L;
	public static final Long PRODUTO_SEM_CLASSIFICACAO = 14L;
	public static final Long PRODUTO_CLASSIFICACAO_INVALIDA = 15L;
	public static final Long PRODUTO_SEM_ORIGEM = 16L;
	public static final Long PRODUTO_ORIGEM_INVALIDA = 17L;
	public static final Long PRODUTO_SEM_METODO_CONTROLE = 18L;
	public static final Long PRODUTO_METODO_CONTROLE_INVALIDO = 19L;
	public static final Long PRODUTO_SEM_UNIDADE = 20L;
	public static final Long PRODUTO_UNIDADE_INVALIDA = 21L;
	public static final Long PRODUTO_FORNECEDOR_INVALIDO = 22L;
	public static final Long PRODUTO_BASE_GRADE_INVALIDO = 23L;
	public static final Long PRODUTO_ATRIBUTOS_GRADE_INVALIDO = 24L;
	public static final Long PRODUTO_GRADE_INVALIDO = 25L;
	public static final Long PRODUTO_GRADE_INATIVA = 26L;
	public static final Long PRODUTO_GRADE_DESATUALIZADO = 27L;
	public static final Long PRODUTO_ATRIBUTOS_GRADE_VALORES_INVALIDO = 28L;
	public static final Long PRODUTO_IDCATEGORIA_NAO_ENCONTRADO = 29L;
	
	public static final Long GRADE_SEM_ID = 32L;
	public static final Long GRADE_SEM_NOME = 33L;
	public static final Long GRADE_SEM_ATRIBUTOS = 34L;
	public static final Long GRADE_ATRIBUTO_INEXISTENTE = 35L;
	
	public static final Long CATEGORIA_SEM_NOME = 51L;
	public static final Long CATEGORIA_UNIDADE_INVALIDA = 52L;
	public static final Long CATEGORIA_CLASSIFICACAO_INVALIDA = 53L;
	public static final Long CATEGORIA_ORIGEM_INVALIDA = 54L;
	public static final Long CATEGORIA_METODO_CONTROLE_INVALIDA = 55L;