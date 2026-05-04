# Introducción a SQL con el SGBD Firebird

➡️ Curso relacionado: **[Introducción a SQL con el SGBD Firebird](https://stahe.github.io/es-sql-firebird-janv-2006/)**

## Resumen

Este documento es una introducción al lenguaje **SQL (Structured Query Language)** tal y como se aplica al **sistema de gestión de bases de datos Firebird**.
Revisa y adapta un documento educativo anterior escrito en **1991 para Oracle**, que a su vez se inspiró en gran medida en la documentación oficial de Oracle y en el libro:

* *SQL – Introducción, programación y dominio*
  de **Christian Marée** y **Guy Ledant**, publicado por Eyrolles. 

SQL es un **lenguaje estándar utilizado para crear, mantener y consultar bases de datos relacionales**.
Es en gran medida independiente del sistema de gestión de bases de datos (SGBD) utilizado, aunque algunos SGBD introducen extensiones propias. 

## ¿Por qué Firebird?

Los ejemplos de este documento utilizan el **SGBD Firebird**.
Esta elección se debe a una característica que resulta especialmente práctica en un contexto educativo: una base de datos Firebird puede **contenerse en un único archivo**.

Esto permite, por ejemplo:

* copiar fácilmente una base de datos a una **memoria USB**
* utilizarla en **diferentes ordenadores** (en casa, en la universidad, en el laboratorio)
* trabajar sin una infraestructura compleja

## Compatibilidad con SQL

Aunque los ejemplos están escritos para Firebird, la mayoría pueden reproducirse con otros SGBD relacionales, por ejemplo:

* MySQL
* PostgreSQL
* Firebird
* SQL Server Express
* Microsoft Access
* Oracle

Todos estos sistemas utilizan SQL, a veces con **variantes o extensiones específicas del producto**.

## Público objetivo

Este documento está dirigido a:

* **principiantes que desean aprender SQL**
* personas que desean **repasar los conceptos básicos del lenguaje**

Se centra en el aprendizaje de **SQL fundamental**.

## Exclusiones del alcance

Hay ciertos temas que se han omitido intencionadamente:

* procedimientos almacenados
* programación avanzada en SQL
* API de SQL
* administración de SGBD

El objetivo es ofrecer una **introducción clara y paso a paso al lenguaje SQL**.

Serge Tahé, enero de 2006