# 📊 Proyecto MySQL : Uso de la IA e impacto en estudiantes y profesionales 

## 📌 Descripción del Proyecto
El conjunto de datos Uso e impacto de la IA en estudiantes y profesionales analiza cómo distintos perfiles de usuarios emplean herramientas de inteligencia artificial en sus estudios, trabajo y vida diaria. Mi objetivo es analizar y comparar los patrones de adopción, uso e impacto de la inteligencia artificial entre estudiantes y profesionales mediante consultas SQL en MySQL, estructurando y validando los datos para identificar qué herramientas, propósitos y niveles de experiencia se asocian con una mayor productividad, precisión, satisfacción y ahorro de tiempo.

## 🗂️Estructura del Proyecto

- [Sobre los Datos](#sobre-los-datos)
- [Tareas](#tareas)
- [Limpieza de Datos](#limpieza-de-datos)
- [Análisis Exploratorio de Datos e Insights](#análisis-exploratorio-de-datos-e-insights)

## Sobre los Datos
Los datos originales, junto con una explicación de cada columna, se pueden encontrar  [aquí](https://www.kaggle.com/datasets/eishatuzzuhra/ai-usage-and-impact-on-students-and-professionals)
El conjunto de datos incluye una sola tabla con datos que contiene información demográfica como edad, género, país, nivel educativo y profesión, junto con información sobre ingresos y tipo de usuario, distribuidos en 300 registros y 19 columnas.
![imagen alt](Imagen/P1.PNG)

## Tareas (Task)

En este análisis, ayudo a saber el uso de la IA con responder lo siguiente:

1. **Perfil de Usuarios:** ¿Cuál es la distribución de usuarios según tipo (Student vs. Professional), país, nivel educativo y género?
2. **Horas de Uso:** ¿Cuál es el promedio de horas diarias de uso de IA (AI_Usage_Hours_Per_Day) en estudiantes frente a profesionales?
3. **Herramientas Preferidas:** ¿Cuáles son las herramientas de IA más utilizadas en general y qué herramienta lidera en cada tipo de usuario (AI_Tool)?
4. **Propósito de Uso:** ¿Para qué actividades (AI_Purpose) se utiliza más la IA y cuál presenta mayor tiempo promedio de uso diario?
5. **Productividad y Precisión:** ¿Cómo varían el puntaje de productividad (Productivity_Score) y la calificación de precisión (Accuracy_Rating) según la herramienta de IA o el propósito de uso?
6. **Ahorro de Tiempo:** ¿Cuántas horas a la semana (Time_Saved_Hours_Per_Week) ahorran en promedio los usuarios y cómo se compara este ahorro frente a sus horas de estudio o trabajo (Work_or_Study_Hours_Per_Day)?
7. **Inversión vs. Impacto:** ¿Existe diferencia en productividad, satisfacción (Satisfaction_Score) y ahorro de tiempo entre quienes pagan por IA (Monthly_AI_Cost > 0) y quienes usan planes gratuitos (Monthly_AI_Cost = 0)?
8. **Nivel de Satisfacción y Recomendación:** ¿Cuál es el promedio de Satisfaction_Score por tipo de usuario y qué porcentaje recomienda la herramienta (Would_Recommend = 'Yes')?
9. **Top Profesiones / Roles:** Identificar las profesiones o áreas de estudio con mayor promedio de uso diario de IA o mayor tiempo ahorrado por semana
10. **Segmentación por Intensidad:** Categorizar a los usuarios según su nivel de uso diario de IA (por ejemplo, Bajo, Moderado y Alto) y comparar su productividad promedio y nivel de recomendación en cada categoría.

## Limpieza de Datos
Antes de realizar el análisis, es fundamental realizar una transformacion y limpieza de datos en excel con Power Query

![imagen alt](Imagen/P2.PNG)

## Análisis Exploratorio de Datos (EDA) e Insights

### Pregunta #1:  ¿Cuál es la distribución de usuarios según tipo (Student vs. Professional), país, nivel educativo y género?
Distribución porcentual, edad promedio e ingreso mensual entre estudiantes y profesionales.

```sql
-- ==========================================
-- TAREA 1: PERFIL DE USUARIOS
-- ==========================================

select user_type,count(*) as total_usuarios,
       round(count(*)*100/sum(count(*)) over(),2) as porcentaje,
       round(avg(age),1) as edad_promedio,
       round(avg(monthly_income),2) as ingreso_promedio
       from ai_uso_impacto
       group by user_type;
```

![imagen alt](Imagen/P3.PNG)

Los estudiantes representan el 52.67% (158 usuarios, edad promedio 22.8 años) frente al 47.33% de profesionales (142 usuarios, edad promedio 36.5 años), con ingresos mensuales mayores en el grupo profesional.

### Pregunta #2: ¿Cuál es el promedio de horas diarias de uso de IA (AI_Usage_Hours_Per_Day) en estudiantes frente a profesionales?
Comparación de horas diarias de uso de IA, dedicación al estudio/trabajo y ahorro semanal por grupo.

```sql    
-- ==========================================
-- TAREA 2: HORAS DE USO (ESTUDIANTES VS PROFESIONALES)
-- ==========================================

select user_type, 
      round(avg(ai_usage_hours_per_day),2) as prom_uso_diario_ia,
      round(avg(work_or_study_hours_per_day),2) as prom_trab_estudio_hrs,
      round(avg(time_saved_hours_per_week),2) as prom_ahorro_semanal_hrs,
      round(avg(satisfaction_score),2) as prom_satisfaccion
      from ai_uso_impacto
      group by user_type;
```
![imagen alt](Imagen/P4.PNG)

Aunque los profesionales trabajan más horas al día (8.16 h vs. 6.14 h), los estudiantes usan la IA ligeramente más (3.09 h/día vs. 2.79 h/día) y ahorran un poco más de tiempo semanal (6.22 h vs. 5.8 h).

### Pregunta #3: ¿Cuáles son las herramientas de IA más utilizadas en general y qué herramienta lidera en cada tipo de usuario (AI_Tool)?
Ranking de herramientas más usadas junto con sus promedios de productividad, precisión y satisfacción.

```sql     
-- ==========================================
-- TAREA 3: HERRAMIENTAS PREFERIDAS
-- ==========================================

select ai_tool,
       count(*) as  usuarios,
       round(avg(productivity_score),2) as prom_productividad,
       round(avg(accuracy_rating),2) as prom_presicion
       from ai_uso_impacto
       group by ai_tool
       order by usuarios desc;
 ```      
![imagen alt](Imagen/P5.PNG)

ChatGPT lidera ampliamente en adopción (122 usuarios), mientras que Copilot (6.33) y Deepseek (5.73) obtienen los mayores promedios de productividad, y Claude destaca en menor precision (3.29)

### Pregunta #4:  ¿Para qué actividades (AI_Purpose) se utiliza más la IA y cuál presenta mayor tiempo promedio de uso diario?
Identificación de las actividades más frecuentes para usar IA y su impacto en la productividad.

```sql
       
-- ==========================================
-- TAREA 4: PROPÓSITO DE USO
-- ==========================================

select ai_purpose,
      count(*) as  usuarios,
      round(avg(ai_usage_hours_per_day),2) as prom_uso_hrs,
      round(avg(productivity_score),2) as prom_productividad
      from ai_uso_impacto
      group by ai_purpose
      order by usuarios desc;
```
![imagen alt](Imagen/P6.PNG)

Coding (70 usuarios) y Writing (49 usuarios) son los usos más frecuentes, pero Research es la actividad con mayor tiempo de uso diario (3.71 h) y Office Work la que reporta mayor productividad (5.95).

### Pregunta #5: ¿Cómo varían el puntaje de productividad (Productivity_Score) y la calificación de precisión (Accuracy_Rating) según la herramienta de IA o el propósito de uso?
Comparación de resultados y tasa de recomendación entre usuarios de planes gratuitos y de pago.

```sql
      
-- ==========================================
-- TAREA 5: INVERSIÓN VS. IMPACTO (GRATIS VS PAGO)
-- ==========================================

select 
    case 
      when monthly_ai_cost > 0 then 'De pago (> $0)'
      else 'Gratuito ($0)'
      end as plan_ia,
	count(*) as usuarios,
    round(avg(productivity_score),2) as prom_productividad,
    round(avg(satisfaction_score),2) as prom_satisfaccion,
    round(avg(time_saved_hours_per_week),2) as prom_ahorro_semanal_hrs,
    round(avg(case 
                when would_recommend = 'Yes' then 100.0
                else 0
                end),1) as pct_recomienda
from ai_uso_impacto
group by plan_ia;
```
![imagen alt](Imagen/P7.PNG)

Pagar por una herramienta no garantiza mejores resultados percibidos: los usuarios gratuitos (145) reportan mayor productividad (5.29 vs. 4.89), satisfacción (6.22 vs. 6.03) y tasa de recomendación (77.9% vs. 70.3%) con un ahorro semanal casi idéntico (6.02 h).

### Pregunta #6:¿Cuántas horas a la semana (Time_Saved_Hours_Per_Week) ahorran en promedio los usuarios y cómo se compara este ahorro frente a sus horas de estudio o trabajo (Work_or_Study_Hours_Per_Day)?
Ranking de las ocupaciones con mayor promedio de ahorro de tiempo semanal mediante funciones de ventana.

```sql

-- ==========================================
-- TAREA 6: TOP PROFESIONES POR AHORRO DE TIEMPO
-- ==========================================

select profession,
       user_type,
       count(*) as usuarios,
       round(avg(time_saved_hours_per_week),2) as prom_ahorro_semanal_hrs,
	   DENSE_RANK() OVER (ORDER BY AVG(time_saved_hours_per_week) DESC) AS ranking_ahorro
from ai_uso_impacto
WHERE profession IS NOT NULL AND profession <> ''
group by profession, user_type
order by prom_ahorro_semanal_hrs DESC
limit 5;
```
![imagen alt](Imagen/P8.PNG)

Los perfiles vinculados a creación de contenido, investigación y tecnología —como Digital Content Writer (16.5 h/sem), AI/ML Student (14.9 h/sem) y Content Strategy Manager (13.5 h/sem)— encabezan el ahorro semanal de tiempo

### Pregunta #7:  ¿Existe diferencia en productividad, satisfacción (Satisfaction_Score) y ahorro de tiempo entre quienes pagan por IA (Monthly_AI_Cost > 0) y quienes usan planes gratuitos (Monthly_AI_Cost = 0)?
Evaluación del nivel de satisfacción y porcentaje de recomendación por tipo de usuario.

```sql

-- ==========================================
-- TAREA 7: NIVEL DE SATISFACCIÓN Y TASA DE RECOMENDACIÓN POR TIPO DE USUARIO
-- ==========================================

select 
   user_type,
   count(*) as total_usuarios,
   round(avg(satisfaction_score),2) as prom_satisfaccion,
   sum(case 
          when lower(trim(would_recommend)) = 'yes' then 1 
          else 0 
          end ) as total_recomiendan,
	round(
       sum(case 
             when lower(trim(would_recommend)) = 'yes' then 1 
             else 0 
             end) * 100/count(*),2) as pct_recomendacion
from ai_uso_impacto
group by user_type
order by prom_satisfaccion desc;
```
![imagen alt](Imagen/P9.PNG)

Ambos grupos mantienen niveles de satisfacción similares (6.20 en estudiantes y 6.04 en profesionales), pero los profesionales muestran una tasa de recomendación ligeramente superior (72.15% vs. 76.06%).

### Pregunta #8: ¿Cuál es el promedio de Satisfaction_Score por tipo de usuario y qué porcentaje recomienda la herramienta (Would_Recommend = 'Yes')?
Ranking de los principales países por cantidad de usuarios, horas de uso y satisfacción.

```sql

-- ==========================================
-- TAREA 8: ANÁLISIS GEOGRÁFICO (TOP PAÍSES POR ADOPCIÓN Y SATISFACCIÓN)
-- ==========================================

select 
    country,
    count(*) as total_usuarios,
    round(avg(ai_usage_hours_per_day),2) as prom_uso_diario_hrs,
    round(avg(productivity_score),2) as prom_productividad,
    round(avg(satisfaction_score),2) as prom_satisfaccion
from ai_uso_impacto
where country is not null 
  and trim(country) <> ''
group by country
order by total_usuarios desc , prom_satisfaccion desc
limit 5;
```
![imagen alt](Imagen/P10.PNG)

India (55 usuarios) y Estados Unidos (34) concentran la mayor cantidad de usuarios, mientras que Canadá destaca por combinar alto uso (3.64 h/día) con alta productividad (5.54) y satisfacción (6.35).

### Pregunta #9:Identificar las profesiones o áreas de estudio con mayor promedio de uso diario de IA o mayor tiempo ahorrado por semana
Clasificación de usuarios según horas diarias de uso (Bajo, Moderado, Alto) para medir su impacto.

```sql

-- ==========================================
-- TAREA 9: SEGMENTACIÓN POR INTENSIDAD DE USO DIARIO (BAJO, MODERADO, ALTO)
-- ==========================================

select
   case 
     when ai_usage_hours_per_day < 2 then '1. Bajo (< 2 hrs)'
     when ai_usage_hours_per_day between 2 and 4 then '2. Moderado (2 - 4 hrs)'
	 else '3. Alto (> 4 hrs)'
   end as nivel_uso_ia,
   count(*) as total_usuarios,
   round(avg(productivity_score),2) as prom_productividad,
   round(avg(accuracy_rating),2) as prom_precision,
   round(avg(time_saved_hours_per_week),2) as prom_ahorro_semanal_hrs,
   round(
       sum(case 
               when lower(trim(would_recommend))= 'yes' then 1
               else 0 
               end)*100/count(*),2) as pct_recomendacion
from  ai_uso_impacto
group by nivel_uso_ia
order by nivel_uso_ia;
```
![imagen alt](Imagen/P11.PNG)

Existe una relación directa clara: a mayor intensidad de uso diario, mayor impacto. Quienes usan IA más de 4 horas al día casi duplican la productividad (7.03 vs. 3.92) y triplican el ahorro semanal (10.68 h vs. 3.53 h) frente a los usuarios de uso bajo (< 2 h).

### Pregunta #10: Categorizar a los usuarios según su nivel de uso diario de IA (por ejemplo, Bajo, Moderado y Alto) y comparar su productividad promedio y nivel de recomendación en cada categoría.
Extracción de las tres herramientas líderes en estudiantes y profesionales usando una CTE y DENSE_RANK()

```sql

-- ==========================================
-- TAREA 10: TOP 3 HERRAMIENTAS DE IA POR TIPO DE USUARIO (CTE + WINDOW FUNCTION)
-- ==========================================

with ranking_herramientas as (
   select 
      user_type,
      ai_tool,
      count(*) as total_usuarios,
      round(avg(productivity_score),2) as prom_productividad,
      round(avg(satisfaction_score),2) as prom_satisfaccion,
      dense_rank() over (
           partition by user_type
           order by count(*) desc, avg(productivity_score) desc ) as puesto
   from ai_uso_impacto
   where  ai_tool is not null
     and trim(ai_tool) <> ''
   group by user_type, ai_tool )
select 
     user_type,
    puesto,
    ai_tool,
    total_usuarios,
    prom_productividad,
    prom_satisfaccion
from ranking_herramientas
where puesto <= 3
order by user_type, puesto;
```
![imagen alt](Imagen/P12.PNG)

ChatGPT y Claude ocupan el primer y segundo lugar tanto en estudiantes como en profesionales; el tercer puesto cambia según el entorno: Claude en profesionales (17 usuarios) y Google Gemini en estudiantes (21 usuarios).

