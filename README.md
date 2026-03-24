# Projeto de estudos: fundamentos CSS

neste repósitorio contém conceitos de estilização web CSS.

## Conteúdo 
- [Conceitos de CSS](#-conceitos-de-css)
  -[CSS Interno](#css-interno)
  -[CSS Externo](#css-externo)
- [Seletores CSS](#-seletores-css)
- [5 tipos de seletores](#5-tipos-de-seletores)

## Conceitos de CSS

Cascadind Stile Sheets (CSS) é usado para estilizar elementos HTML.A aplicação pode ser feita de formas diferentes.

### CSS interno

O CSS interno é inserido diretamente no arquivo HTML  dentro da tag `<style>`, localizada na seção `<head>`. É útil para estilos únicos em uma única página.

```html
<head>
    <style>
        body { backgroud-color : #f0f0f0 }
        h1 { color: blue; }
    <style>
</head>
```
### CSS Interno

O Css externo reside em um arquivo separado como extensão `.css`. Usando  a tag `<link>` para levar a referencia dentro do `<head>`. Recomendado o uso para melhor pratica para manuntenção com sites com varias páginas.

```html
<head>
    link rel="stylesheet" href="style.css"
</head>
```

## Seletores CSS

Seletores CSS são padrões usados para selecionas os elementos HMTL que você deseja estilizas. São os endereços para encontrar elementos na página.

## 5 Tipos de Seletores

### 1. Seletor Universal (*): seleciona todos os elementos da página

`CSS`
```html
* {margin: 0; padding: 0;}
```

### 2. Seletor de tipo'tag (ex: h1 , p ): Seleciona elementos com base no nome ta tag 

`CSS`
```html
p { font-size: 16px; }
```
### 3. Seletor de Classe (.): Seleciona elementos com um atributo `class` específico. Pode ser reutilizado.

`CSS`
```html
.botao-azul {backgroud-color: blue; }
```
### 4. Seletor de ID(#): Selecione um único elemento com um atributo `id` especifico. Deve ser ùnico na página.

`CSS`
```html
#cabecalho-principal {height: 100px; }
```
### 5. Seletor de Atributos ([]): Seleciona elementos baseados na presença ou valor de um atributo.

`CSS`
```html
input[type="text"] {border: 1px solid gray; }
```



# ATVsala
