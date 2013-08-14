### Códigos comuns

* **0:** Operação realizada com sucesso.
* **3:** Objeto nulo.

### Produto
* **10:** Produto sem descrição.
* **11:** Produto sem categoria.
* **12:** Produto sem ncm.
* **13:** Produto com ncm inválido.
* **14:** Produto sem classificação.
* **15:** Produto com classificação inválida.
* **16:** Produto sem origem.
* **17:** Produto com origem inválida.
* **18:** Produto sem método de controle.
* **19:** Produto com método de controle inválido.
* **20:** Produto sem unidade.
* **21:** Produto com unidade inválida.
* **22:** Produto com fornecedor inválido.
* **23:** Produto .

* **42:** Objeto já existe.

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