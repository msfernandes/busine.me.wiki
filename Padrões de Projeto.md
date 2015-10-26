###Consumo da API

Consumir os recursos de uma API RestFUL é uma tarefa repetitiva, onde, para cada recurso, o algorítmo é o mesmo:

1. Acessar a URL do recurso
2. Transformar o JSON da resposta em objetos Python
3. Retornar uma lista com os objetos

Entretanto, a forma com que o JSON é transformado em objeto pode variar de acordo com o recurso. Busline, por exemplo, possui em seus atributos outras models (Company e Terminal), que chegam por meio do mesmo JSON e também devem ser transformados em objetos, fazendo com que a implementação não seja exatamente igual, apesar do algorítmo ser o mesmo dos outros recursos.

Para resolver esse problema, foi adota o padrão **Template Method**, onde definimos: 

* os métodos *all()* e *filter()* como os métodos templates
* os métodos *url()* e *api_model()* como métodos abstratos, que devem ser implementados para cada recurso
* os métodos *get_list(json)* e *json_to_object(json, clz)* como métodos que podem ser sobrescritos, mas possuem um comportamento padrão.

[[images/template-method.png]]