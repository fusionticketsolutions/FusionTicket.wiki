This is where Events, Seats, and Orders go after they cancel.

They will stay here until the database has no further need for them.


{{Image:garbage.jpg|frame|List of deleted items.}}

If an item remains in the garbage after you press ‘**Empty**’ it means the item is still in use by another event or order.
\\
You should not see any Orphaned Database Records; however, if you do they will have to be removed manually from the db.

;#;

^ **List of Orphan fixes** ^^
|   **Event**   ||
^ cat_id    |Recreate missing seats for this category \\ category_numbering,  category_size -(SELECT count (seat_id)  |
^ pm_id     |Clear the link to the removed placemap   |
^ stat_id   |Recreate this missing stat record    |
^ group_id  |Clear the link to this removed eventgroup    |
^ ort_id    |No Action Yet    |
^ main_id   |No Action Yet    |
|  **Event_stat**  ||
^ event_id   |Remove ALL old Event_stat records    |
|  **Category**   ||
^ pm_id     |No Action    |
^ stat_id   |Recreate this missing stat record     |
^ event_id  |Remove this category, event is already removed     |
^ pmp_id    |Clear the link to the removed placemapPart     |
^ zeros     |Clear all zero identifiers in the Catagory table     |
| **Category_stat** ||
^ cat_id    |Remove ALL old category_stat records  |
|  **Discount**  ||
^ event_id  |Remove this Discount, event is already removed    |
| **Spoint** ||
^ user_id   |Recreate missing user info for this pos    |
| **Order**    ||
^ handling_id | |
^ reemited_id | |
^ user_id     |Recreate missing user info for this order    |
^ owner_id    |Recreate missing POS login for this pos    |
^ zeros       |Clear all zero identifiers in the order table   |
|  **PlaceMap**  ||
^ ort_id      | ||
^ event_id    |Remove this placemap, event is already removed   |
^ zeros      |Clear all zero identifiers in the PlaceMap table   |
|  **PlaceMapPart**  ||
^ pm_id   |  |
^ ort_id  |  |
^ event_id  |  |
^ zeros     |Clear all zero identifiers in the PlaceMapPart table   |
| **PlaceMapZone**  ||
^ pm_id | |
|   **Seat**  ||
^ pmz_id  |  |
^ pmp_id  |  |
^ disc_id  |  |
^ order_id  |Release the order lock from this seats    |
^ event_id  |Remove the seats with the already deleted event   |
^ user_id   |Recreate missing user info for this seats   |
^ cat_id    |Remove the seats with the deleted category   |
^ zeros     |Clear all zero identifiers in the seat table   |

;#;

[[Admin|<<Back to Admin]]
