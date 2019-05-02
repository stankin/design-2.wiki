# 1. Понятие комплексного типа данных, способы его описания в формате XSD и использования при проектировании прикладных программных интерфейсов (API).

**Комплексный тип данных** - тип данных, который может содержать другие элементы и/или атрибуты.

В XSD описывается как complexType [1].
Пример:
`<xs:element name="note">
  <xs:complexType>
    <xs:sequence>
      <xs:element name="to" type="xs:string"/>
      <xs:element name="from" type="xs:string"/>
      <xs:element name="heading" type="xs:string"/>
      <xs:element name="body" type="xs:string"/>
    </xs:sequence>
  </xs:complexType>
</xs:element>`
Создаст комплексный тип note, содержащий строковые элементы to, from, heading, body.

**При проектировании прикладных программных интерфейсов (API) используется для:**
* Указание структуры XML файла.
* Валидации структуры XML файла.
* Генерации кода.

## Список использованных источников:
1. [Сайт "XSD элемент complexType"](https://msiter.ru/references/xsd-elements/complextype)