it is quite simple layout with a matrix of array's:

    { ZONE, ROW, SEAT, CATEGORY, SEAT_ID, STATUS }
    ZONE can be a 'L' for label, a number having the zone_ident or null.
    CATEGORY will be required and will be the category_ident.
    ROW and SEAT are the visual names for the row and seat.
    SEAT_ID when the event is published this field will be filled with the value from the seat table
    STATUS can be one of this:
        define('PM_STATUS_FREE', 0);
        define('PM_STATUS_OCC', 1);
        define('PM_STATUS_RESP', 2);
        define('PM_STATUS_HOLD', 3);
        define('PM_STATUS_RES', 4);

     When ZONE is 'L' then the structure looks like:
     { 'L', LABEL_TYPE[, LABEL_SIZE, LABEL_TEXT] }
     LABEL_TYPE can be one of this:
        'RE', 'RW', 'SS', 'SN' for showing the seat numbering
        'T' to show a text. LABEL_SIZE, LABEL_TEXT are needed here.
        'E' to show the exit image.
