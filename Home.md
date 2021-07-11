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