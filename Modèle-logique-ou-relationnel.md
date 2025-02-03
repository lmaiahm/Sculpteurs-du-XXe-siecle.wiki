person(pk_person, name, gender, death_date, fk_birth, father_name_fk, mother_name_fk, father_occupation_fk, mother_occupation_fk, notes)

birth(pk_birth, date, fk_geographical_place, sources)

appellation(pk_appellation, name, fk_person, sources)

geographical_place(pk_geographical_place, name, definition, longitude, latitude, fk_geographical_place_type, notes)

geographical_place_type(pk_geographical_place_type, name, definition, fk_parent_geographical_place_type, notes)

pursuit(pk_pursuit, begin_date, end_date, fk_person, fk_education, fk_occupation, fk_organisation, fk_artwork, sources)

education(pk_education, name, type, fk_geographical_place, notes)

occupation(pk_occupation, name, definition, notes)

organisation(pk_organisation, name, definition, notes)

artwork(pk_artwork, name, type, fk_art_movement, notes)

art_movement(pk_art_movement, name, definition, fk_person, notes)

award(pk_award, name, type, award_date, fk_person, notes)
