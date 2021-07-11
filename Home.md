# Construindo a aplicação Web

Optei por escolher o microframework Flask por que é um framework mais simples e exige um menor conjunto de dependências e bibliotecas para trabalhar com o ambiente http para request e response. 

O Flask usa o padrão MTV (Model Template View) e com isso, nossa aplicação vai seguir as convenções recomendadas pelo Flask. 

As páginas html ficam na pasta template. Essas páginas html são renderizadas nos controladores via render_template(). Por exemplo, para exibir a tela de login: 

```python:
render_template("auth/login.html")
```

O Flask pode passar valores de variáveis para as páginas html via parâmetros passados na renderização da página. Por exemplo, para listar os dados dos usuários já cadastrados na aplicação: 

```python:
return render_template("usuario/listar.html", usuario = g.user['username'], 
            profilePic=g.user['image'], titulo="Usuários", usuarios=lista_usuarios)
```

A página usuario/listar.html interpreta os parâmetros via a expression language do jinja: 

```html:
 {% for item in usuarios %}
 <tr role="row" class="even">
     <td tabindex="0" class="sorting_1">{{ item["id"] }}</td>
     <td> <img src="{{ url_for('static', filename='uploads/' + item["image"]) }}" alt="User Image" class="img-size-50"> </td>
     <td>{{ item["name"] }}</td>
     <td>{{ item["username"] }}</td>
 </tr>
 {% endfor%}
```

Para chamar as rotas de cadastro é preciso chamar a rota no html, por exemplo, na página criar.html do repositório: 

```html:
 <form role="form" action="{{ url_for('repositorio.criar')}}" method="post">
```

Com isso, os dados do formulário são enviados via post para o /criar do controlador de repositório passando os dados 'name' e 'link' do repositório:

```python:
...
    if request.method == "POST":
        name = request.form["name"]
        link = request.form["link"]
...
```

Caso dê tudo certo, o novo repositório é inserido e redireciona para a página listar.html de repositórios
```python:
return redirect(url_for("repositorio.listar"))
```

Para usar o Bootstrap é preciso criar uma pasta static no projeto principal do Flask. 

Para inserir o bootstrap nas páginas html basta inserir usando a tag link. Na nossa aplicação optamos por usar o adminlte que é um template html, css e js completo para controle administrativo.  

```html:
<!-- Theme style -->
  <link rel="stylesheet" href="/static/dist/css/adminlte.min.css">
```

Para reaproveitar código html em comum o Flaks oferece o esquema de templates em blocos. No nosso caso foi criado o bloco base.html