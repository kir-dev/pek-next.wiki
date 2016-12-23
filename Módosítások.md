Database:

    ALTER TABLE usr_private_attrs ADD COLUMN privacy BIGINT NOT NULL DEFAULT 0;
    UPDATE usr_private_attrs SET privacy = 1 WHERE visible = true;