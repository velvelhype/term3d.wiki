## check argument
* how many arguments (argc may be 2.)
* if argc != 2, what to do ?

## check file format
* first line may be "ply".
* contains "element vertex N".
* contains "element face M".
* contains N vertices in "x y z"(float).
* contains M faces in "num i i i ..."(int).

## DONE - parse file to struct
* open filestream
* set elem_vertexe, face.
* read each vertexes.
* read each faces.
** if face is not triangle, convert face to some triangles.

## ray from eye to each screen and judge collision.

## set output strings.

## display and animate.