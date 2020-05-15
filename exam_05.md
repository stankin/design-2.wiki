# Методология RUP (Rational Unified Process). Основные части описания прецедентов (Use Case) и их изображение на диаграммах прецедентов.  Понятие очереди в теории массового обслуживания. Виды и способы организации очередей в объектно-ориентированном программировании.   

**<br> [Rational Unified Process (RUP)](https://ru.wikipedia.org/wiki/Rational_Unified_Process)** — методология разработки программного обеспечения, созданная компанией Rational Software (1996-2003).                                                
Перечень всех составных частей полного (текстового) описания прецедентов
         1. Идентификатор прецедента          
            Как можно идентифицировать прецедент в его контексте?              
         2. Название прецедента                  
            Как называется процесс деятельности (activity)?                
         3. Контекст                
            Что является внешней средой для описываемой деятельности?                 
         4. Участники (actors) и цели (goals)                  
            Кто или что взаимодействует с системой для достижения определенных целей?                
         5. Предусловия (pre-conditions)                   
            Что должно произойти, прежде чем Use Case может стартовать?                    
         6. Постусловия (post-conditions)                 
            Что является успешным результатом?                   
         7. Основной поток (main flow)                  
            Что нужно сделать для перехода от предусловий к постусловиям?              
         8. Исключения (exceptions)                  
            Что может пойти не так?                
         9. Альтернативы (alternates)                    
            Что может повлиять на путь перехода от предусловий к постусловиям?              
        10. Временные параметры                 
            Триггер (событие, стартующее прецедент)               
            Номинальная частота повторения прецедента            
            Продолжительность прецедента                                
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
			<h3 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Основной1</span></span></span></h3>
			</td>
		</tr>
		<tr>
			<td style="width:147.5pt">
			<h3 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Название прецедента</span></span></span></h3>
			</td>
			<td style="width:147.5pt">
			<h3 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Основной2</span></span></span></h3>
			</td>
		</tr>
			<tr>
			<td style="width:147.5pt">
			<h4 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Контекст</span></span></span></h4>
			</td>
			<td style="width:147.5pt">
			<h4 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Основной3</span></span></span></h4>
			</td>
		</tr>	
		<tr>
			<td style="width:147.5pt">
			<h5 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Участники и цели</span></span></span></h5>
			</td>
			<td style="width:147.5pt">
			<h4 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Основной3</span></span></span></h4>
			</td>
		</tr>
		<tr>
			<td style="width:147.5pt">
			<h5 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Предусловия</span></span></span></h5>
			</td>
			<td style="width:147.5pt">
			<h5 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Основной4</span></span></span></h5>
			</td>
		</tr>
		<tr>
			<td style="width:147.5pt">
			<h6 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Постусловия/span></span></span></h6>
			</td>
			<td style="width:147.5pt">
			<h6 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Основной5</span></span></span></h6>
			</td>
		</tr>
		<tr>
			<td style="width:147.5pt">
			<h7 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">основной поток</span></span></span></h7>
			</td>
			<td style="width:147.5pt">
			<h7 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Основной6</span></span></span></h7>
			</td>
		</tr>
		<tr>
			<td style="width:147.5pt">
			<h8 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Исключения</span></span></span></h8>
			</td>
			<td style="width:147.5pt">
			<h8 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Основной7</span></span></span></h8>
			</td>
		</tr>
		<tr>
			<td style="width:147.5pt">
			<h9 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Альтернативы</span></span></span></h9>
			</td>
			<td style="width:147.5pt">
			<h9 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Основной8</span></span></span></h9>
			</td>
		</tr>
		<tr>
			<td style="width:147.5pt">
			<h10 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Временные параметры: Триггер (событие, стартующее прецедент), Номинальная частота повторения прецедента, Продолжительность прецедента</span></span></span></h10>
			</td>
			<td style="width:147.5pt">
			<h10 style="text-align:center"><span style="color:#333333"><span style="font-size:16px"><span style="font-family:Arial,Helvetica,sans-serif">Основной9</span></span></span></h10>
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
