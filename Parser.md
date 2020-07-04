Переводит токены в node, затем строит их них дерево 

### типы node 
'enum class nodeType {
	START,
	EXPR,
	STATEMENT,
	IF,
	ELSE,
	VAR,
	NODE,
	CONSTANT, // Число
	ADD,  // Сложение
	SUB,  // Вычитание
	MUL, // Умножение
	DIV,   // Деление
	BINOP,
	STR,
	FACTOR,
	PAR,
	TERM,
	RESERVED,
	COMP,
	VARDECL,
	VARTYPE,
	DECL,
	VARLIST,
	DESIGNATOR,
	PROG,
	UNIT,
	PROGRAM_BLOCK,
	USES,
	INTERFACE_SECTION,
	BLOCK,
	SECTION,
	TYPE,
	ARRAY_CONST,
	SUBRANGE_EXPR,
	INPUT,
	OUTPUT,
	FOR_LOOP,
	STATEMENT_LIST,
	VAR_SECTION,
	WITH,
	WHILE,
	ARRAY_TYPE,
	PROCEDURE,
	PARAMS,
	PARAM,
	FUNCTION,
	FUNCCALL,
	AND,
  };'