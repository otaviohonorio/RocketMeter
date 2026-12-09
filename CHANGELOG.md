# Rocket Meter 0.99.5

- Fixed: during combat, a healer who did no damage did not show on the meter until the fight ended. Since patch
  12.1.7 the game hides each player's specialization in combat, and the meter used it to match the healing list with
  the damage list; it now matches by class (and by you), so the healer's row and the healing of the other players show
  while the fight is on. With two players of the same class in the group, the cell the meter cannot tell apart stays
  empty instead of showing someone else's number.
