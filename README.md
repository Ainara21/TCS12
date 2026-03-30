# TCS12

 1. Buscar el informe del crimen

```sql
SELECT *
FROM crime_scene_report
WHERE type = 'murder'
  AND date = 20180115
  AND city = 'SQL City';
```

Con esta consulta busqué el informe del crimen filtrando por fecha y ciudad.

2. Buscar al primer testigo

```sql
SELECT *
FROM person
WHERE address_street_name = 'Northwestern Dr'
ORDER BY address_number DESC
LIMIT 1;
```

En el informe ponía que el primer testigo vivía en la última casa de Northwestern Dr, así que ordené las casas de esa calle de mayor a menor número y me quedé con la primera.

3. Buscar a la segunda testigo

```sql
SELECT *
FROM person
WHERE name LIKE 'Annabel%'
  AND address_street_name = 'Franklin Ave';
```

La segunda pista decía que la otra testigo se llamaba Annabel y que vivía en Franklin Ave, así que busqué a una persona con ese nombre en esa calle.

4. Entrevistas de los testigos

```sql
SELECT *
FROM interview
WHERE person_id IN (14887, 16371);
```

Cuando ya tenía a los dos testigos, busqué sus entrevistas para encontrar las pistas del asesinato.

5. Buscar sospechosos en el gimnasio

```sql
SELECT *
FROM get_fit_now_member
WHERE id LIKE '48Z%'
  AND membership_status = 'gold';
```

En la primera entrevista decía que el asesino tenía una bolsa del gimnasio y que su número de socio empezaba por 48Z y que era miembro "gold". Con esta consulta filtré a los socios que cumplían esas condiciones y salían 2.

6. Comprobar quién estuvo en el gimnasio el 9 de enero

```sql
SELECT *
FROM get_fit_now_check_in
WHERE membership_id IN ('48Z7A', '48Z55')
  AND check_in_date = 20180109;
```

La segunda testigo dijo que reconoció al asesino en el gimnasio el 9 de enero de 2018. Con esta consulta comprobé quién había estado allí ese día y como habían estado los dos sospechosos, comprobé la matrícula del ccoche.

7. Cruzar los sospechosos con las licencias de conducir

```sql
SELECT person.id,
       person.name,
       person.license_id,
       drivers_license.plate_number,
       drivers_license.gender,
       drivers_license.hair_color
FROM person
JOIN drivers_license ON person.license_id = drivers_license.id
WHERE person.id IN (28819, 67318)
  AND drivers_license.plate_number LIKE '%H42W%';
```

La última pist decía que el coche del asesino tenía una matrícula que contenía H42Wasí que  crucé la tabla de personas con la de licencias de conducir y filtré por esa parte de la matrícula.Aparecía solo una persona, el asesino.

RESPUESTA FINAL

Después de seguir todas las pistas, el sospechoso que encaja con las pruebas es JEREMY BOWERS, el único que coincidia con todos los datos.