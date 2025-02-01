person(pk_person, name, gender, death_date, fk_birth)

birth(pk_birth, date, sources, fk_geographical_place)

appellation(pk_appellation, name, sources, fk_person)

geographical_place(pk_geographical_place, name, definition, longitude, latitude, fk_geographical_place_type)

geographical_place_type(pk_geographical_place_type, name, definition, fk_parent_geographical_place_type)

pursuit(pk_pursuit, begin_date, end_date, sources, fk_person, fk_education, fk_occupation, fk_organisation, fk_artwork)

education(pk_education, name, type, fk_geographical_place)

occupation(pk_occupation, name, definition)

organisation(pk_organisation, name, definition)

artwork(pk_artwork, name, type, fk_art_movement)

art_movement(pk_art_movement, name, definition, fk_person)

award(pk_award, name, type, award_date, fk_person)
