person(pk_person, name, gender, death_date, fk_birth, fk_appellation)

birth(pk_birth, date, fk_geographical_place)

geographical_place(pk_geographical_place, name, definition, longitude, latitude)

geographical_place_type(pk_geographical_place_type, name, definition, fk_geographical_place)

appellation (pk_appellation, pk_person, name, name type, sources)

artwork (pk_artwork, type, material, art movement)


