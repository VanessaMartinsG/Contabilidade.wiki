##	 Padronização - Projeto Gestão Contábil

### Identação, Quebras de Linhas, Separadores e Delimitadores
 - Utilizar padrão de 4 espaços para tabulação.
 - Sempre utilizar ponto e vírgula **`;`** após um comando.
 - Abrir chaves na mesma linha de definição do objeto **|** sempre fechar na próxima linha após o último comando do bloco.
 - Sempre quebrar linha ao fechar um bloco, antes de se iniciar um novo.
 - Adicionar um espaço em branco entre operadores e operandos.
 - Adicionar espaço em branco após utilização de vírgula.
~~~~
/*Código Exemplo*/
const  objeto  = {
	...
}   
 
function  função() {
	...
}
 ~~~~
### Nomeclatura
Todos os objetos do código devem ser nomeados em **inglês**. No JavaScript e Sass as váriaveis e métodos devem seguir o padrão **camelCase**, enquanto as funções, o padrão **UpperCamelCase**. Para nomeclatura de classes html, deverá ser utilizado o padrão **camelCase + BEM**.
Para arquivos deve-se tentar utilizar nomes simples e não compostos (caso contrário, deverá ser adotado o padrão **camelCase**). O nome do arquivo deve identificar a qual tela, funcionalidade ou conjunto de funcionalidades se destina.

### Organização de Arquivos
Todos os arquivos de estilização devem ser inseridos no path **/src/scss/**.
Os arquivos javascript deverão ser adicionados em **/src/js/**
