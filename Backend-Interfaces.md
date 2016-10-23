Extension provides following backend interfaces under Backend "Products"
menu item:

 1. [Log](#log)
 2. [Relations grid](#relations-grid)
    - [Relation page](#relation-page)

![Also Viewed Products Menu](images/backend-interfaces/menu-products.png)

## Log

Log shows you recently created/updated products relations, that are not
processed yet.

The main purposes of this grid are:

 -  Check if the module is working well
 -  Run "Process Log" manually

[![Also Viewed Products Log](images/backend-interfaces/log-grid.png)](images/backend-interfaces/large/log-grid.png)

## Relations grid

Relations grid - is a list of all relations with their additional info:

 -  Weight
 -  Position
 -  Status
 -  Last Update Time

Grid filters allows you to find specific relation and edit it at the
[relation page](#relation-page).

[![Also Viewed Products Relations](images/backend-interfaces/relations-grid.png)](images/backend-interfaces/large/relations-grid.png)

## Relation page

Relation page provides an ability to manage relation status, weight and
position. Additionally you have an ability to synchronize the same values
for the "inversed" relation.

[![Also Viewed Relation Page](images/backend-interfaces/relation-page.png)](images/backend-interfaces/large/relation-page.png)

**Weight** - is a popularity of particlular relation. The higher the weight of
relation - the higher its reliability.

**Position** - is used for manual relations sort order, without manipulation
with "weight" attribute.

**Inversed Relation** - is a "mirrored" relation (Eg. "A to B" and "B to A").
In most cases you'd like to have the same values for both relations.
