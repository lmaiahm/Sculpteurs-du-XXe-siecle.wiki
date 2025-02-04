person(pk_person, name, gender, death_date, fk_birth, fk_father_name, fk_mother_name, fk_father_occupation, fk_mother_occupation, notes)

birth(pk_birth, date, fk_geographical_place, sources)

appellation(pk_appellation, name, fk_person, sources)

geographical_place(pk_geographical_place, name, definition, longitude, latitude, fk_geographical_place_type, notes)

geographical_place_type(pk_geographical_place_type, name, definition, fk_parent_geographical_place_type, notes)

pursuit(pk_pursuit, begin_date, end_date, fk_person, fk_education, fk_occupation, fk_organisation, fk_artwork, sources)

education(pk_education, name, type, fk_geographical_place, notes)

occupation(pk_occupation, name, definition, notes)

organisation(pk_organisation, name, definition, notes)

artwork(pk_artwork, name, date, type, fk_person, notes)

art_movement(pk_art_movement, name, definition, notes)

award(pk_award, name, type, award_date, fk_person, notes)

artwork_artmovement(fk_artwork, fk_art_movement)
