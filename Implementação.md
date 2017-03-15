# Informações do sistema

O sistema irá trabalhar com os seguintes dados:
- lista
- professor
- dúvida
- matéria

# Tabelas 

Atributos de list:
 - nome: varchar(45)
 - fk_teacher: integer

Atributos de teacher:
 - nome: varchar(45)
 - fk_subject: integer

Atributos de dout:
 - questao: integer
 - details: varchar(255)
 - fk_list: integer

Atributos de subject:
 - nome: varchar(45)
