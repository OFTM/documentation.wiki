# fencer
* name
  * Text
* surname
  * Text
* birthdate
  * Date
* sex
  * FS sex
* ids
  * FS ids n-m
* weapon
  * FS weapon

# referee
* name
  * Text
* surname
  * Text

# sex
* name
  * Text

# tournament
* name
  * Text
* type
  * FS type
* ageclass
  * INT
* sex
  * FS sex
* fencer
  * FS fencer n-m

# leaderboard
* tournament
  * FS tournament
* fencer
  * FS fencer
* rank
  * INT
* hitsrecv
  * INT
* hitsdealt
  * INT

# combats
* fencer1
  * FS fencer
* fencer2
  * FS fencer
* tournament
  * FS tournament
* hits1
  * INT
* hits2
  * INT
* rounds
  * INT 
  * ???
* referee
  * FS referee