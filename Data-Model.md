
# 🗃️ Modelos de Datos

## 🎞️ Film
- id: Long
- title: String
- genre: String
- releaseDate: LocalDate
- duration: Integer
- viewed: Boolean
- director: Director

## 🎬 Director
- id: Long
- name: String
- lastName: String
- birthDate: LocalDate
- nationality: String
- awarded: Boolean

## 🔗 Relaciones
- Un `Film` tiene un único `Director`.
- Un `Director` puede tener varias `Film`.