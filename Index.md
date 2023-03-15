<html>

<head>
    <title>Página Principal</title>
</head>

<body>

    <h1 id="inicio">Blog Artigos Aulas Introdução ao HTML na Prática </h1>
    <hr />

    <h2>Índices Aulas</h2>

    <ul>
        <li><a href="#menu1" title="Ferramentas Utilizadas">Ferramentas Utilizadas</a></li>

        <li><a href="#menu2" title="Inspetor de Elementos">Inspetor de Elementos</a></li>

        <li><a href="#menu3" title="Estrutura Básica do HTML">Estrutura Básica do HTML</a></li>

        <li><a href="#menu4" title="Falando sobre Tags">Falando sobre Tags</a></li>

        <li><a href="#menu5" title="Atributos das Tags">Atributos das Tags</a></li>

        <li><a href="#menu6" title="Textos">Textos</a></li>

        <li><a href="#menu7" title="Listas Ordenadas e Náo Ordenadas">Listas Ordenadas e Náo Ordenadas</a></li>

        <li><a href="#menu8" title="Links">Links</a></li>

        <li><a href="#menu8" title="Links">Referências</a></li>
    </ul>

    <h2 id="menu1">Ferramentas Utilizadas</h2>
    <small><a href="#inicio">Voltar</a></small>

    <p>
        Para começar os estudos de HTML usaremos o Programa VS Code.
        Para isto precisamore instalar em sua máquina.<br>
        Acesse o link <a href="https://code.visualstudio.com/" target="_blank"><b>Baixar VS Code</b></a> em seguida
        siga o processo de instalação.
    </p>

    <h2 id="menu2">Inspetor de Elementos</h2>
    <small><a href="#inicio">Voltar</a></small>

    <p>
        Se você trabalha com muitos sites, provavelmente, está sempre em busca de maneiras mais rápidas e eficientes de
        fazer as coisas. Nesse caso, a ferramenta para inspecionar elemento, disponível na maioria dos principais
        navegadores, pode ser um recurso útil para ter em mãos.<br>

        Com ela, você pode identificar rapidamente as classes CSS, visualizar alterações em elementos de uma página,
        simular um site em dispositivos móveis e muito mais.<br>
    </p>

    <h3 id="menu2">O que é a ferramenta de inspecionar elemento?</h3>

    <p>
        A ferramenta de inspecionar elemento é um utilitário que permite visualizar o código-fonte subjacente de
        qualquer página web. Além disso, você pode usá-la para fazer alterações temporárias e ver os resultados em tempo
        real, deixando o código-fonte original intacto.<br>

        Isso é extremamente útil se você precisa testar uma alteração ou diagnosticar um problema. Também pode ser de
        grande valia se você encontrar um site com um recurso de que goste e estiver curioso para saber como ele foi
        implementado.<br>

        A maioria dos principais navegadores, incluindo Chrome, Firefox e Safari, oferece algumas variações dessa
        ferramenta. Vamos ver como acessá-la em cada um deles.
    </p><br>

    <h2 id="menu3">Estrutura Básica do HTML</h2>
    <small><a href="#inicio">Voltar</a></small>

    <p>
        O documento HTML sempre inicia com o que chamamos de estrutura básica. Esta estrutura é quase que imutável.
        Sempre será dessa forma e você sempre, sempre começará seu HTML começando por esse código. Geralmente os
        editores como o Sublime Text já tem atalhos para iniciar os documentos HTMLs com essa estrutura, logo, você não
        precisa se preocupar em decorá-la, mas é bom que faça. Veja abaixo como ela se inicia:<br>
    </p>


    <pre class="lang-html prettyprint linenums"><ol class="linenums"><li class="L0"><span class="dec">&lt;!DOCTYPE html&gt;</span></li><li class="L1"><span class="tag">&lt;html</span><span class="pln"> </span><span class="atn">lang</span><span class="pun">=</span><span class="atv">"pt-br"</span><span class="tag">&gt;</span></li><li class="L2"><span class="pln">  </span><span class="tag">&lt;head&gt;</span></li><li class="L3"><span class="pln">    </span><span class="tag">&lt;title&gt;</span><span class="pln">Título da página</span><span class="tag">&lt;/title&gt;</span></li><li class="L4"><span class="pln">    </span><span class="tag">&lt;meta</span><span class="pln"> </span><span class="atn">charset</span><span class="pun">=</span><span class="atv">"utf-8"</span><span class="tag">&gt;</span></li><li class="L5"><span class="pln">  </span><span class="tag">&lt;/head&gt;</span></li><li class="L6"><span class="pln">  </span><span class="tag">&lt;body&gt;</span></li><li class="L7"><span class="pln">    Aqui vai o código HTML que fará seu site aparecer.</span></li><li class="L8"><span class="pln">  </span><span class="tag">&lt;/body&gt;</span></li><li class="L9"><span class="tag">&lt;/html&gt;</span></li></ol>
    </pre>

    <p>
        É possível compreender o documento em HTML de uma maneira muito simples, através de uma divisão de blocos das
        tags essenciais, conforme a a seguinte estrutura:<br><br>
    </p>

    <h3>Definição do documento (doctype)</h3>
    Cabeça (head)
    Corpo (body)
    Doctype - Definindo o documento
    Uma coisa importante: SEMPRE deve existir o doctype, que é este código
    <!DOCTYPE html>.

    O doctype não é uma tag HTML, mas uma instrução para o navegador e outros programas que podem ler seu site, que
    o código encontrado ali é um código HTML. Assim eles sabem o que fazer para mostrar seu site da melhor forma
    possível. Lembre-se: o doctype é OBRIGATÓRIO e deve ser sempre a PRIMEIRA LINHA do seu documento.

    <h3>HEAD</h3>
    <p>
        Contém informações que não são transpostas visivelmente para o usuário/leitor do documento. São dados
        implícitos, de uso e controle do documento: vinculação com outros arquivos, aplicação de lógica de programação
        de scripts e metadados. Na prática, todo o conteúdo do cabeçalho fica delimitado entre a abertura e fechamento
        tag head.
    </p>

    <h3>BODY</h3>
    <p>
        Trata-se do documento em si, ou seja, a informação legível para o usuário/leitor do documento. É todo e qualquer
        texto que se deseja apresentar, assim como toda e qualquer forma de mídia de saída (imagens, sons,
        miniaplicativos embutidos, conteúdo multimídia, etc). Além disso, toda a apresentação de entrada de dados
        (formulários) também se aplica neste seção do documento. Na prática, o corpo do documento é delimitado pelo par
        de tags.

        <body> e </body>.
    </p>

    <p>
        Este é o preceito básico que deve estar muito bem claro para você: onde as marcações se aplicam, e quais são os
        resultados deste modelo. Por exemplo: se vocês deseja informar conteúdo textual para saída legível ao usuário do
        seu sistema web, esta marcação deverá obrigatoriamente estar no bloco do corpo da página. Ainda: para definir
        qual o tipo de codificação da página (uma meta informação do documento), esta deve obrigatoriamente estar
        marcada no cabeçalho do mesmo documento.
    </p>

    <p>

        Dentro do elemento BODY sua estrutura de página terá os elementos semânticos da construção da sua página, onde
        serão declarados e identificados cabeçalhos, rodapé, conteúdo principal, etc.<br>
    </p><br>

    <h2 id="menu4">Falando sobre Tags</h2>
    <small><a href="#inicio">Voltar</a></small>

    <h3>O que são tags HTML?</h3>
    <p>
        As tags são usadas para informar ao navegador a estrutura do site. Ou seja: quando se escreve um código em HTML,
        as tags serão interpretadas pelo navegador, produzindo assim a estrutura e o conteúdo visual da página.

        A principal característica das tags é estarem sempre dentro dos sinais de chevron (sinal de “maior que” e “menor
        que”), ou seja: <>.
    </p>

    <p>
        As tags HTML são divididas em dois tipos: as que precisam de fechamento e as que não precisam de fechamento. As
        tags que precisam de fechamento possuem a sintaxe <tag> </tag>, já as que não precisam de fechamento possuem
        como estrutura
        <tag />.

        Além disso, uma mesma tag pode receber um ou mais atributos, que possuirá um valor que modifica sua estrutura ou
        funcionalidade.
    </p>



    <br>
    <h2 id="menu5">Atributos das Tags</h2>
    <small><a href="#inicio">Voltar</a></small>

    <p>
        Os atributos são usados para personalizar as tags, modificando sua estrutura ou funcionalidade. Igualmente, os
        atributos são utilizados para atribuir uma classe ou id a um elemento.<br>

        A maioria das tags tem seus próprios atributos. Contudo, existem alguns atributos genéricos que podem ser
        utilizados na maioria das tags HTML, vamos estudá-los:<br>

    <ul>
        <li>
            <b>class=”…“ –</b>Atribui uma classe ao elemento (uma classe pode ser utilizada para um ou mais elementos);
        </li>

        <li>
            <b>id=”…“ – </b>Atribui um id ao elemento (um id deve ser único, ou seja atribuído a um único elemento);
        </li>

        <li>
            <b>style=”…” – </b>Permite incluir elementos CSS (estilos) dentro da tag;
        </li>

        <li>
            <b>vlang=”…” – </b>Define o idioma principal do elemento;
        </li>

        <li>
            <b>title=”…” – </b>Define o título do elemento;
        </li>

        <li>
            <b>alt=”…” – </b>Define um texto alternativo e, por isso, é muito utilizado em imagens, auxilia nas práticas
            de SEO;
        </li>

        <li>
            <b>hidden – </b>Oculta o elemento;
        </li>

        <li>
            <b>align=”…” – </b>Permite definir o padrão de alinhamento desse elemento, como por exemplo: right, center,
            left e
            justify;
        </li>

        <li>
            <b>width=”…” – </b>Define uma largura para o elemento;
        </li>

        <li>
            <b>height=”…” –</b>Define uma altura para o elemento.
        </li>


    </ul>


    </p>

    <br>
    <h2 id="menu6">Textos</h2>
    <small><a href="#inicio">Voltar</a></small>

    <p>
        Em HTML temos muitas opções para formatação de textos. Para deixá-los mais interessantes e visualmente muito
        mais agradáveis.

        Para isso temos abaixo as principais opções:


    </p>

    <ul>
        <li>
            Tipo de Fonte
        </li>

        <li>
            Tamanho da Fonte
        </li>

        <li>
            Cor da Fonte
        </li>


    </ul>

    <br> <!-- Linha para dar uma quebra -->
    <h2 id="menu7">Listas Ordenadas e Náo Ordenadas</h2>
    <small><a href="#inicio">Voltar</a></small>

    <p>
        Lista é um importante recurso de HTML, pois permite criarmos tópicos de textos para uma melhor exemplificação de
        um determinado assunto.
        São recursos extremamente usados, inclusive quando nem imaginamos que ele esta sendo usado, como no caso de
        menus. Hoje, boa parte dos menus em HTML é feito com listas.

    </p>

    <h3>Há três tipos de listas:</h3>

    <ul>
        <li>
            Não ordenada
        </li>

        <li>
            Ordenada ou numerada
        </li>

        <li>
            De definição - usada para fazer comentários sobre os itens expostos
        </li>

    </ul>

    <h3>Listas não ordenadas</h3>
    As listas não numeradas são usadas para listar itens, sem se preocupar com sua sequência. Chamamos de lista de
    marcadores apenas.

    As tags usadas para criar uma lista não ordenada são <strong>ul</strong> e <strong>li</strong>. A tag
    <strong>ul</strong> é usada para definir a lista e a tag <strong>li</strong> é usada para cada item da lista.

    <h3>Listas ordenadas ou numerada</h3>

    As listas ordenadas ou numeradas são usadas para indicar alguma sequência ou numeração

    As tags usadas para criar uma lista ordenada são <strong>lo</strong>ol e <strong>li</strong>. A tag ol é usada para
    definir a lista e a tag <strong>li</strong> é usada para cada item da lista.


    <h3>Listas de definição</h3>

    <ul>
        <li>&lt;dl&gt; definition list - cria a lista de definição</li>
        <li>&lt;dt&gt; definition term - onde o termo é proposto</li>
        <li>&lt;dd&gt; definition definition - onde o termo é definido</li>
    </ul>

    <br> <!-- Linha para dar uma quebra -->
    <h2 id="menu8">Links</h2>
    <small><a href="#inicio">Voltar</a></small>

    <p>
        Desde a origem da internet, o que torna a web o que ela é hoje é justamente a possibilidade de vincular um
        documento a qualquer outro documento ou recurso. Essa função é chamada de hiperlink ou link. Mas afinal de
        contas, o que são os links HTML?<br>

        O link HTML, nada mais é que uma função do HTML que permite inserir os hiperlinks em diversos elementos, como
        textos e imagens. Um link precisa sempre apontar para uma URL (endereço) existente em seu site. Caso contrário,
        você poderá obter uma mensagem de erro 404.<br> 

        A tag link do HTML está presente desde a primeira versão, criada por Tim Berners-Lee.<br>
    </p>


    <br> <!-- Linha para dar uma quebra -->
    <h2 id="menu8">Referências</h2>
    <small><a href="#inicio">Voltar</a></small>

    <p>
        Com ela, você pode identificar rapidamente as classes CSS, visualizar alterações em elementos de uma página,
        simular um site em dispositivos móveis e muito mais.<br>
    </p>


    https://www.hostgator.com.br/blog/como-utilizar-o-inspecionar-elemento/
    https://tableless.github.io/iniciantes/manual/html/estruturabasica.html
    https://www.homehost.com.br/blog/tutoriais/tags-html/



</html>