# Looney Fit --- Calculadora de IMC

Aplicação web simples para calcular o Índice de Massa Corporal (IMC),
consultar a classificação apresentada pelo sistema e visualizar uma
associação temática com personagens Looney Tunes.

## Visão geral

O **Looney Fit** foi desenvolvido com HTML, CSS e JavaScript, sem
necessidade de instalação de dependências via `npm` ou de um processo de
compilação.

A interface oferece: - Campos para informar peso e altura. - Cálculo do
IMC e exibição do resultado com uma casa decimal. - Classificação em
faixas de IMC. - Estimativa de faixa de peso correspondente ao intervalo
de IMC de 18,5 a 24,9. - Indicador visual na escala de IMC. - Associação
temática entre a classificação e um personagem. - Exemplos preenchidos
para testar a calculadora. - Histórico local dos três cálculos mais
recentes, com opção para limpar os registros. - Ilustração local dos
personagens e mensagem alternativa caso a imagem não seja carregada.

## Estrutura do projeto

Mantenha os arquivos nesta estrutura:

``` text
Looney-Fit/
├── index.html
├── README.md
└── assets/
    └── looney-tunes.png
```

**Importante:** não mova `looney-tunes.png` para fora da pasta `assets`.
O HTML utiliza o caminho relativo `assets/looney-tunes.png`.

## Como executar localmente

1.  Baixe ou clone o repositório.
2.  Entre na pasta do projeto.
3.  Abra `index.html` diretamente no navegador.

Para executar por um servidor HTTP local, use:

``` bash
python -m http.server 8000
```

Depois, acesse `http://localhost:8000`.

Não é necessário instalar pacotes para executar a aplicação.

## Tecnologias utilizadas

-   **HTML5** --- estrutura da página.
-   **CSS** --- apresentação e identidade visual.
-   **Tailwind CSS via CDN** --- utilitários de estilo carregados
    externamente.
-   **JavaScript puro (Vanilla JS)** --- cálculo, validação, atualização
    da interface e histórico.
-   **LocalStorage** --- armazenamento do histórico no navegador.
-   **Google Fonts e Material Symbols** --- fontes e ícones carregados
    externamente.

> A aplicação não possui backend nem banco de dados. O histórico fica
> armazenado no `localStorage` do navegador e não é sincronizado entre
> dispositivos.

## Fórmula e faixas utilizadas

A aplicação aceita altura em centímetros (por exemplo, `175`) ou em
metros (por exemplo, `1,75`).

``` text
IMC = peso (kg) / altura (m)²
```

  IMC              Classificação exibida
  ---------------- -----------------------
  Abaixo de 18,5   Abaixo do peso
  De 18,5 a 24,9   Peso ideal
  De 25,0 a 29,9   Sobrepeso
  30,0 ou mais     Obesidade

A faixa de peso de referência é calculada usando os limites de IMC de
18,5 e 24,9 para a altura informada.

## Limitações e observações

-   O projeto é demonstrativo e educativo; não substitui avaliação ou
    orientação de profissionais de saúde.
-   As faixas acima são referências gerais de IMC para adultos. **Não
    devem ser usadas para interpretar o IMC de crianças e
    adolescentes**, cuja avaliação depende de idade e sexo, com curvas
    ou percentis apropriados.
-   O IMC é um indicador de triagem e, isoladamente, não determina o
    estado de saúde de uma pessoa.
-   Tailwind CSS, Google Fonts e Material Symbols são carregados por
    serviços externos. Sem internet, a página pode apresentar diferenças
    visuais ou não carregar algumas fontes e ícones. O cálculo em
    JavaScript e a ilustração local não dependem desses serviços.
-   O histórico é específico do navegador e pode ser apagado ao limpar
    os dados locais do site.

## Publicação no GitHub Pages

1.  Envie `index.html`, `README.md` e a pasta `assets` para o
    repositório.
2.  No GitHub, abra **Settings → Pages**.
3.  Em **Build and deployment**, escolha **Deploy from a branch**.
4.  Selecione a branch principal e a pasta `/ (root)`.
5.  Salve e aguarde a publicação.
6.  Acesse o endereço informado pelo GitHub Pages.

Certifique-se de que `index.html` esteja na raiz da pasta publicada e
que `assets/looney-tunes.png` seja enviado junto.

## Manutenção

-   Para alterar textos, estrutura ou comportamento, edite `index.html`.
-   Para substituir a ilustração, mantenha o nome `looney-tunes.png` e o
    caminho `assets/looney-tunes.png`, ou atualize o atributo `src` no
    HTML.
-   Se a imagem não estiver disponível, a aplicação exibe uma mensagem
    alternativa no espaço reservado à ilustração.

## Direitos de uso

Antes de publicar o projeto em um repositório público, confirme que você
possui autorização para distribuir a ilustração e quaisquer outros
materiais de terceiros incluídos. Os personagens Looney Tunes pertencem
aos respectivos titulares de direitos. Este repositório não declara
afiliação ou endosso oficial.

## Licença

Nenhuma licença de código foi especificada neste projeto. Se desejar
permitir reutilização, modificação e distribuição por terceiros, escolha
e adicione uma licença apropriada (por exemplo, MIT) e confirme que
todos os arquivos incluídos podem ser distribuídos sob esses termos.
