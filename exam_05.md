# Методология RUP (Rational Unified Process). Основные части описания прецедентов (Use Case) и их изображение на диаграммах прецедентов.  Понятие очереди в теории массового обслуживания. Виды и способы организации очередей в объектно-ориентированном программировании.   

**<br> [Rational Unified Process (RUP)](https://ru.wikipedia.org/wiki/Rational_Unified_Process)** — методология разработки программного обеспечения, созданная компанией Rational Software (1996-2003).                                                
** <br> [Rational Unified Process](https://www.intuit.ru/studies/courses/1040/209/lecture/5382?page=3)** - это методология создания программного обеспечения, оформленная в виде размещаемой на Web базы знаний, которая снабжена поисковой системой.

Продукт Rational Unified Process (RUP)разработан и поддерживается Rational Software. Он регулярно обновляется с целью учета передового опыта и улучшается за счет проверенных на практике результатов.                                  

RUP обеспечивает строгий подход к распределению задач и ответственности внутри организации-разработчика. Его предназначение заключается в том, чтобы гарантировать создание точно в срок и в рамках установленного бюджета качественного ПО, отвечающего нуждам конечных пользователей.                            

RUP способствует повышению производительности коллективной разработки и предоставляет лучшее из накопленного опыта по созданию ПО, посредством руководств, шаблонов и наставлений по пользованию инструментальными средствами для всех критически важных работ, в течение жизненного цикла создания и сопровождения ПО. Обеспечивая каждому члену группы доступ к той же самой базе знаний, вне зависимости от того, разрабатывает ли он требования, проектирует, выполняет тестирование или управляет проектом - RUP гарантирует, что все члены группы используют общий язык моделирования и процесс, имеют согласованное видение того, как создавать ПО. В качестве языка моделирования в общей базе знаний используется Unified Modeling Language (UML), являющийся международным стандартом.                           

Особенностью RUP является то, что в результате работы над проектом создаются и совершенствуются модели. Вместо создания громадного количества бумажных документов, RUP опирается на разработку и развитие семантически обогащенных моделей, всесторонне представляющих разрабатываемую систему. RUP - это руководство по тому, как эффективно использовать UML. Стандартный язык моделирования, используемый всеми членами группы, делает понятными для всех описания требований, проектирование и архитектуру системы.                              
                              
<table border="1" cellspacing="0" class="MsoTableGrid" style="border-collapse:collapse; border:solid windowtext 1.0pt; margin-left:36.0pt">
	<tbody>
		<tr>
			<td style="width:147.5pt">
			<h3 style="margin-left:0cm; margin-right:0cm; text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Части полного описания прецедента</span></span></span></h3>
			</td>
			<td style="width:147.5pt">
			<h3 style="margin-left:0cm; margin-right:0cm; text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Изображение</span></span></span></h3>
			</td>
		</tr>
		<tr>
			<td style="width:147.5pt">
			<h3 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Идентификатор прецедента</span></span></span></h3>
			</td>
			<td style="width:147.5pt">
			<h3 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">----</span></span></span></h3>
			</td>
		</tr>
		<tr>
			<td style="width:147.5pt">
			<h3 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Название прецедента</span></span></span></h3>
			</td>
			<td style="width:147.5pt">
			<h3 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Эллипс с надписью</span></span></span></h3>
			</td>
		</tr>
			<tr>
			<td style="width:147.5pt">
			<h4 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Контекст</span></span></span></h4>
			</td>
			<td style="width:147.5pt">
			<h4 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">---</span></span></span></h4>
			</td>
		</tr>	
		<tr>
			<td style="width:147.5pt">
			<h5 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Участники и цели</span></span></span></h5>
			</td>
			<td style="width:147.5pt">
			<h4 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Человечек</span></span></span></h4>
			</td>
		</tr>
		<tr>
			<td style="width:147.5pt">
			<h5 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Предусловия</span></span></span></h5>
			</td>
			<td style="width:147.5pt">
			<h5 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Стрелка с надписью</span></span></span></h5>
			</td>
		</tr>
		<tr>
			<td style="width:147.5pt">
			<h6 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Постусловия</span></span></h6>
			</td>
			<td style="width:147.5pt">
			<h6 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Эллипс с надписью</span></span></span></h6>
			</td>
		</tr>
		<tr>
			<td style="width:147.5pt">
			<h7 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Основной поток</span></span></span></h7>
			</td>
			<td style="width:147.5pt">
			<h7 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Стрелка с надписью</span></span></span></h7>
			</td>
		</tr>
		<tr>
			<td style="width:147.5pt">
			<h8 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Исключения</span></span></span></h8>
			</td>
			<td style="width:147.5pt">
			<h8 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">---</span></span></span></h8>
			</td>
		</tr>
		<tr>
			<td style="width:147.5pt">
			<h9 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Альтернативы</span></span></span></h9>
			</td>
			<td style="width:147.5pt">
			<h9 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Стрелка с надписью</span></span></span></h9>
			</td>
		</tr>
		<tr>
			<td style="width:147.5pt">
			<h10 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Временные параметры: Триггер (событие, стартующее прецедент), Номинальная частота повторения прецедента, Продолжительность прецедента</span></span></span></h10>
			</td>
			<td style="width:147.5pt">
			<h10 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">---</span></span></span></h10>
			</td>
		</tr>
</table>

**<br> [Очередь в теории массового обслуживания](https://r1ban.ru/likbez/TMO.htm)** - это множество заявок, поступивших в систему массового обслуживания (СМО), обслуживание которых ещё не началось по причине занятости всех приборов в системе.

**<br> [Очередью в объектно-ориентированном программирование](https://prog-cpp.ru/data-queue/)** называется упорядоченный набор элементов, которые могут удаляться с её начала и помещаться в её конец.
Существует несколько способов реализации очереди:      
         • с помощью одномерного массива;               
         • с помощью связанного списка;          
         • с помощью реализации на двух стеках. 

**Первый способ** представляет очередь в виде массива и двух целочисленных переменных.
Преимущества данного метода: возможна незначительная экономия памяти по сравнению со вторым способом; проще в разработке.
Недостатки: максимальное количество элементов в очереди ограничено размером массива. При его переполнении требуется перевыделение памяти и копирование всех элементов в новый массив.

**Второй способ** основан на работе с динамической памятью. Очередь представляется в качестве линейного списка, в котором добавление/удаление элементов идет строго с соответствующих его концов.
Преимущества данного метода: размер очереди ограничен лишь объёмом памяти.
Недостатки: сложнее в разработке; требуется больше памяти; при работе с такой очередью память сильнее фрагментируется; работа с очередью несколько медленнее.

**Реализация на двух стеках** Методы очереди могут быть реализованы на основе двух стеков.
Такой способ реализации наиболее удобен в качестве основы для построения персистентной очереди

**<br> [Существуют следующие виды очередей](https://www.intuit.ru/studies/courses/648/504/lecture/11457?page=2)** 
   1. односторонние (линейный список, в котором все операции вставки и удаления выполняются только на одном из концов списка);       
   2. двухсторонние (структура данных, в которой элементы можно добавлять и удалять как в начало, так и в конец);                   
   3. очереди с приоритетом (абстрактный тип данных в программировании, поддерживающий две обязательные операции — добавить элемент и извлечь максимум (минимум)).

#Взаимосвязь вопросов

Программы могут быть актерами прецедентов. Прецеденты представляют собой номинальную частоту, которая создает задачу массового обслуживания. Очереди нужны для случая, когда ресурсы программы (скорость выполнения) не обеспечивает моментальной обработки запросов. 
