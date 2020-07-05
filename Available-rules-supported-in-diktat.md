+--------+--------+--------+--------+--------+--------+--------+--------+
| Chap   | Standa | Rule   | Descri | Fix    | Tests  | Config | FixMe  |
|        | rd     | name   | ption  |        |        |        |        |
| \      |        |        |        |        |        |        |        |
+========+========+========+========+========+========+========+========+
| 1      | 1.3    |     PA | **Chec | yes    |     Pa | no     | 1.  Do |
|        |        | CKAGE_ | k**:   |        | ckageN |        | main   |
|        |        | NAME_M | warns  |        | amingW |        |     na |
|        |        | ISSING | if     |        | arnTes |        | me     |
|        |        |        | packag |        | t      |        |     sh |
|        |        |        | e      |        |        |        | ould   |
|        |        |        | name   |        |   miss |        |     no |
|        |        |        | is     |        | ing pa |        | t      |
|        |        |        | missin |        | ckage  |        |     be |
|        |        |        | g      |        | name ( |        |     ha |
|        |        |        | in a   |        | check) |        | rdcode |
|        |        |        | file   |        |        |        | d.     |
|        |        |        |        |        |     Pa |        |     It |
|        |        |        | **Fix* |        | ckageN |        |     sh |
|        |        |        | *:     |        | amingF |        | ould   |
|        |        |        | automa |        | ixTest |        |     be |
|        |        |        | ticall |        |        |        |     mo |
|        |        |        | y      |        |   miss |        | ved    |
|        |        |        | adds   |        | ing co |        |     to |
|        |        |        | packag |        | mpany  |        |     ex |
|        |        |        | e      |        | name ( |        | tra    |
|        |        |        | direct |        | fix)   |        |     co |
|        |        |        | ive    |        |        |        | nfigur |
|        |        |        | with   |        |        |        | ation. |
|        |        |        | the    |        |        |        | 2.  Re |
|        |        |        | name   |        |        |        | cursiv |
|        |        |        | that   |        |        |        | ely    |
|        |        |        | starts |        |        |        |     fi |
|        |        |        | from   |        |        |        | x      |
|        |        |        | the    |        |        |        |     al |
|        |        |        | domain |        |        |        | l      |
|        |        |        | name   |        |        |        |     im |
|        |        |        | (in    |        |        |        | ports  |
|        |        |        | exampl |        |        |        |     in |
|        |        |        | e      |        |        |        |     pr |
|        |        |        | -      |        |        |        | oject. |
|        |        |        | com.hu |        |        |        | 3.  Fi |
|        |        |        | awei)  |        |        |        | x      |
|        |        |        | and    |        |        |        |     th |
|        |        |        | contai |        |        |        | e      |
|        |        |        | ns     |        |        |        |     di |
|        |        |        | the    |        |        |        | rector |
|        |        |        | real   |        |        |        | y      |
|        |        |        | direct |        |        |        |     wh |
|        |        |        | ory    |        |        |        | ere    |
|        |        |        |        |        |        |        |     th |
|        |        |        | \      |        |        |        | e      |
|        |        |        |        |        |        |        |     co |
|        |        |        |        |        |        |        | de     |
|        |        |        |        |        |        |        |     is |
|        |        |        |        |        |        |        |     st |
|        |        |        |        |        |        |        | ored.  |
|        |        |        |        |        |        |        | 4.  Ma |
|        |        |        |        |        |        |        | ke     |
|        |        |        |        |        |        |        |     th |
|        |        |        |        |        |        |        | is     |
|        |        |        |        |        |        |        |     ch |
|        |        |        |        |        |        |        | eck    |
|        |        |        |        |        |        |        |     is |
|        |        |        |        |        |        |        | olated |
|        |        |        |        |        |        |        |     fr |
|        |        |        |        |        |        |        | om     |
|        |        |        |        |        |        |        |     do |
|        |        |        |        |        |        |        | main   |
|        |        |        |        |        |        |        |     na |
|        |        |        |        |        |        |        | me     |
|        |        |        |        |        |        |        |     ad |
|        |        |        |        |        |        |        | dition |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 1      | 1.3    |     PA | **Chec | yes    |     Pa | no     | 1.  Re |
|        |        | CKAGE_ | k:**   |        | ckageN |        | cursiv |
|        |        | NAME_I | warns  |        | amingW |        | ely    |
|        |        | NCORRE | if     |        | arnTes |        |     up |
|        |        | CT_CAS | packag |        | t      |        | date   |
|        |        | E      | e      |        |        |        |     al |
|        |        |        | name   |        |   pack |        | l      |
|        |        |        | is in  |        | age na |        |     im |
|        |        |        | incorr |        | me sho |        | ports  |
|        |        |        | ect    |        | uld be |        |     in |
|        |        |        | (non-l |        |  in a  |        |     th |
|        |        |        | ower)  |        | lower  |        | e      |
|        |        |        | case   |        | case ( |        |     pr |
|        |        |        |        |        | check) |        | oject. |
|        |        |        | **Fix: |        |        |        |        |
|        |        |        | **     |        |     Pa |        |        |
|        |        |        | automa |        | ckageN |        |        |
|        |        |        | ticall |        | amingF |        |        |
|        |        |        | y      |        | ixTest |        |        |
|        |        |        | update |        |        |        |        |
|        |        |        | the    |        |        |        |        |
|        |        |        | case   |        |   inco |        |        |
|        |        |        | in     |        | rrect  |        |        |
|        |        |        | packag |        | case o |        |        |
|        |        |        | e      |        | f pack |        |        |
|        |        |        | name   |        | age na |        |        |
|        |        |        |        |        | me (fi |        |        |
|        |        |        | \      |        | x)     |        |        |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 1      | 1.3    |     PA | **Chec | yes    |     Pa | no     | 1.  Fi |
|        |        | CKAGE_ | k:**   |        | ckageN |        | x      |
|        |        | NAME_I | warns  |        | amingW |        |     th |
|        |        | NCORRE | if     |        | arnTes |        | e      |
|        |        | CT_PRE | packag |        | t      |        |     di |
|        |        | FIX    | e      |        |        |        | rector |
|        |        |        | name   |        |   pack |        | y      |
|        |        |        | does   |        | age na |        |     wh |
|        |        |        | not    |        | me sho |        | ere    |
|        |        |        | start  |        | uld st |        |     th |
|        |        |        | with   |        | art fr |        | e      |
|        |        |        | the    |        | om dom |        |     co |
|        |        |        | compan |        | ain na |        | de     |
|        |        |        | y's    |        | me     |        |     is |
|        |        |        | domain |        |        |        |     st |
|        |        |        |        |        |     Pa |        | ored.  |
|        |        |        | **Fix: |        | ckageN |        | 2.  Re |
|        |        |        | **     |        | amingF |        | cursiv |
|        |        |        | automa |        | ixTest |        | ely    |
|        |        |        | ticall |        |        |        |     up |
|        |        |        | y      |        |        |        | date   |
|        |        |        | update |        |   fixi |        |     al |
|        |        |        | the    |        | ng inc |        | l      |
|        |        |        | prefix |        | orrect |        |     im |
|        |        |        | in the |        |  domai |        | ports  |
|        |        |        | packag |        | n name |        |     in |
|        |        |        | e      |        |  (fix) |        |     th |
|        |        |        | name   |        |        |        | e      |
|        |        |        |        |        | \      |        |     pr |
|        |        |        |        |        |        |        | oject. |
|        |        |        |        |        |        |        | 3.  Do |
|        |        |        |        |        |        |        | main   |
|        |        |        |        |        |        |        |     na |
|        |        |        |        |        |        |        | me     |
|        |        |        |        |        |        |        |     sh |
|        |        |        |        |        |        |        | ould   |
|        |        |        |        |        |        |        |     no |
|        |        |        |        |        |        |        | t      |
|        |        |        |        |        |        |        |     be |
|        |        |        |        |        |        |        |     ha |
|        |        |        |        |        |        |        | rdcode |
|        |        |        |        |        |        |        | d.     |
|        |        |        |        |        |        |        |     It |
|        |        |        |        |        |        |        |     sh |
|        |        |        |        |        |        |        | ould   |
|        |        |        |        |        |        |        |     be |
|        |        |        |        |        |        |        |     mo |
|        |        |        |        |        |        |        | ved    |
|        |        |        |        |        |        |        |     to |
|        |        |        |        |        |        |        |     ex |
|        |        |        |        |        |        |        | tra    |
|        |        |        |        |        |        |        |     co |
|        |        |        |        |        |        |        | nfigur |
|        |        |        |        |        |        |        | ation. |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 1      | 1.3    |     PA | **Chec | [no]{} |     Pa | no     | 1.  Ad |
|        |        | CKAGE_ | k:**   |        | ckageN |        | d      |
|        |        | NAME_I | warns  |        | amingW |        |     au |
|        |        | NCORRE | if     |        | arnTes |        | tofix  |
|        |        | CT_SYM | packag |        | t      |        |     fo |
|        |        | BOLS   | e      |        |        |        | r      |
|        |        |        | name   |        |   unde |        |     at |
|        |        |        | has    |        | rscore |        |     le |
|        |        |        | incorr |        |  excep |        | ast    |
|        |        |        | ect    |        | tions  |        |     co |
|        |        |        | symbol |        | - inco |        | nverti |
|        |        |        | s      |        | rrect  |        | ng     |
|        |        |        | like   |        | unders |        |     un |
|        |        |        | unders |        | core c |        | dersco |
|        |        |        | core   |        | ase    |        | re     |
|        |        |        | or     |        |        |        |     to |
|        |        |        | non-AS |        |   inco |        |     a  |
|        |        |        | CII    |        | rrect  |        |     do |
|        |        |        | letter |        | symbol |        | t      |
|        |        |        | s/digi |        |  in pa |        |     or |
|        |        |        | ts.\   |        | ckage  |        |     re |
|        |        |        | Except |        | name   |        | placin |
|        |        |        | ion:   |        |        |        | g      |
|        |        |        | unders |        |   unde |        |     it |
|        |        |        | cores  |        | rscore |        | 2.  Fi |
|        |        |        | that   |        |  excep |        | x      |
|        |        |        | are    |        | tions  |        |     th |
|        |        |        | used   |        | - posi |        | e      |
|        |        |        | for    |        | tive c |        |     di |
|        |        |        | differ |        | ase -  |        | rector |
|        |        |        | entiat |        | keywor |        | y      |
|        |        |        | ing    |        | d      |        |     wh |
|        |        |        | of     |        |        |        | ere    |
|        |        |        | keywor |        | \      |        |     th |
|        |        |        | ds     |        |        |        | e      |
|        |        |        | in a   |        | \      |        |     co |
|        |        |        | name.  |        |        |        | de     |
|        |        |        |        |        |        |        |     is |
|        |        |        | **Fix: |        |        |        |     st |
|        |        |        | no but |        |        |        | ored.  |
|        |        |        | will   |        |        |        | 3.  Co |
|        |        |        | be**   |        |        |        | ver    |
|        |        |        |        |        |        |        |     au |
|        |        |        |        |        |        |        | tofix  |
|        |        |        |        |        |        |        |     wi |
|        |        |        |        |        |        |        | th     |
|        |        |        |        |        |        |        |     te |
|        |        |        |        |        |        |        | sts\   |
|        |        |        |        |        |        |        |     \  |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 1      | 1.3    |     PA | **Chec | [yes]{ |     Pa | no     | 1.  Ma |
|        |        | CKAGE_ | k:**   | }      | ckageP |        | ke     |
|        |        | NAME_I | warns  |        | athFix |        |     th |
|        |        | NCORRE | if the |        | Test   |        | is     |
|        |        | CT_PAT | path   |        |        |        |     ch |
|        |        | H      | for a  |        |    fix |        | eck    |
|        |        |        | file   |        | ing pa |        |     is |
|        |        |        | does   |        | ckage  |        | olated |
|        |        |        | not    |        | name t |        |     fr |
|        |        |        | match  |        | hat di |        | om     |
|        |        |        | with a |        | ffers  |        |     do |
|        |        |        | packag |        | from a |        | main   |
|        |        |        | e      |        |  path  |        |     na |
|        |        |        | name   |        | (fix)  |        | me     |
|        |        |        |        |        |        |        |     cr |
|        |        |        | **Fix: |        |    fix |        | eation |
|        |        |        | **     |        |  missi |        | 2.  Re |
|        |        |        | replac |        | ng pac |        | cursiv |
|        |        |        | ing    |        | kage n |        | ely    |
|        |        |        | incorr |        | ame wi |        |     up |
|        |        |        | ect    |        | th a p |        | date   |
|        |        |        | packag |        | roper  |        |     al |
|        |        |        | e      |        | locati |        | l      |
|        |        |        | name   |        | on (fi |        |     im |
|        |        |        | with   |        | x)     |        | ports  |
|        |        |        | the    |        |        |        |     in |
|        |        |        | name   |        |    fix |        |     th |
|        |        |        | constr |        | ing pa |        | e      |
|        |        |        | ucted  |        | ckage  |        |     pr |
|        |        |        | from a |        | name t |        | oject. |
|        |        |        | path   |        | hat di |        | 3.  Fi |
|        |        |        | to the |        | ffers  |        | x      |
|        |        |        | file.  |        | from a |        |     th |
|        |        |        |        |        |  path  |        | e      |
|        |        |        |        |        |        |        |     di |
|        |        |        |        |        |    wit |        | rector |
|        |        |        |        |        | hout d |        | y      |
|        |        |        |        |        | omain  |        |     wh |
|        |        |        |        |        | (fix)  |        | ere    |
|        |        |        |        |        |        |        |     th |
|        |        |        |        |        |    fix |        | e      |
|        |        |        |        |        |  missi |        |     co |
|        |        |        |        |        | ng pac |        | de     |
|        |        |        |        |        | kage n |        |     is |
|        |        |        |        |        | ame wi |        |     st |
|        |        |        |        |        | th a p |        | ored.  |
|        |        |        |        |        | roper  |        | 4.  Ad |
|        |        |        |        |        | locati |        | d      |
|        |        |        |        |        | on     |        |     te |
|        |        |        |        |        |        |        | st     |
|        |        |        |        |        |    wit |        |     me |
|        |        |        |        |        | hout d |        | chanis |
|        |        |        |        |        | omain  |        | m      |
|        |        |        |        |        | (fix)  |        |     to |
|        |        |        |        |        |        |        |     te |
|        |        |        |        |        |        |        | st     |
|        |        |        |        |        |        |        |     ch |
|        |        |        |        |        |        |        | ecker  |
|        |        |        |        |        | \      |        |        |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 1      | 1.4    |     CL | **Chec | [yes]{ |     Id | no     | 1.  Re |
|        |        | ASS_NA | k**:   | }      | entifi |        | cursiv |
|        |        | ME_INC | warns  |        | erNami |        | ely    |
|        |        | ORRECT | if the |        | ngWarn |        |     up |
|        |        |        | Class/ |        | Test   |        | date   |
|        |        |        | Enum/I |        |        |        |     us |
|        |        |        | nterfa |        |    che |        | ages   |
|        |        |        | ce     |        | ck cla |        |     of |
|        |        |        | name   |        | ss nam |        |     th |
|        |        |        | does   |        | e (che |        | is     |
|        |        |        | not    |        | ck)    |        |     cl |
|        |        |        | match  |        |        |        | ass    |
|        |        |        | Pascal |        |    che |        |     in |
|        |        |        | case\  |        | ck ide |        |     th |
|        |        |        | (["(\[ |        | ntifie |        | e      |
|        |        |        | A-Z\]\ |        | rs cas |        |     pr |
|        |        |        | [a-z0- |        | e form |        | oject  |
|        |        |        | 9\]+)+ |        | at (ch |        | 2.  Ch |
|        |        |        | "]{sty |        | eck -  |        | eck    |
|        |        |        | le="co |        | negati |        |     an |
|        |        |        | lor: r |        | ve)    |        | d      |
|        |        |        | gb(106 |        |        |        |     de |
|        |        |        | ,135,8 |        |     Id |        | cide   |
|        |        |        | 9);"}) |        | entifi |        |     th |
|        |        |        |        |        | erNami |        | e      |
|        |        |        | **Fix* |        | ngFixT |        |     be |
|        |        |        | *:     |        | est    |        | tter   |
|        |        |        | fixing |        |        |        |     wa |
|        |        |        | the    |        |    inc |        | y      |
|        |        |        | case:  |        | orrect |        |     on |
|        |        |        | if the |        |  class |        |     co |
|        |        |        | it is  |        |  name  |        | nverti |
|        |        |        | some   |        | (fix)  |        | ng     |
|        |        |        | fixed  |        |        |        |     id |
|        |        |        | case   |        |        |        | entifi |
|        |        |        | (like  |        |        |        | er     |
|        |        |        | snake/ |        |        |        |     to |
|        |        |        | camel) |        |        |        |     Pa |
|        |        |        | - with |        |        |        | scalCa |
|        |        |        | word   |        |        |        | se     |
|        |        |        | saving |        |        |        | 3.  [N |
|        |        |        | .      |        |        |        | eed    |
|        |        |        | If not |        |        |        |     to |
|        |        |        | - will |        |        |        |     ad |
|        |        |        | restor |        |        |        | d      |
|        |        |        | e      |        |        |        |     ch |
|        |        |        | Pascal |        |        |        | ecks   |
|        |        |        | Case   |        |        |        |     us |
|        |        |        | as is. |        |        |        | ing    |
|        |        |        |        |        |        |        |     na |
|        |        |        |        |        |        |        | tural  |
|        |        |        |        |        |        |        |     la |
|        |        |        |        |        |        |        | nguage |
|        |        |        |        |        |        |        |     pr |
|        |        |        |        |        |        |        | ocessi |
|        |        |        |        |        |        |        | ng     |
|        |        |        |        |        |        |        |     to |
|        |        |        |        |        |        |        |     ch |
|        |        |        |        |        |        |        | eck    |
|        |        |        |        |        |        |        |     th |
|        |        |        |        |        |        |        | at     |
|        |        |        |        |        |        |        |     cl |
|        |        |        |        |        |        |        | ass    |
|        |        |        |        |        |        |        |     na |
|        |        |        |        |        |        |        | me     |
|        |        |        |        |        |        |        |     co |
|        |        |        |        |        |        |        | ntains |
|        |        |        |        |        |        |        |     on |
|        |        |        |        |        |        |        | ly     |
|        |        |        |        |        |        |        |     no |
|        |        |        |        |        |        |        | uns]{} |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 1      | 1.3    |     IN | **Chec | \      |     Pa | no     | 1.  Re |
|        |        | CORREC | k**:   |        | ckageN |        | cursiv |
|        |        | T_PACK | warns  |        | amingF |        | ely    |
|        |        | AGE_SE | if     |        | ixTest |        |     up |
|        |        | PARATO | unders |        |        |        | date   |
|        |        | R      | core   |        |    inc |        |     us |
|        |        |        | is     |        | orrect |        | ages   |
|        |        |        | incorr |        |  usage |        |     of |
|        |        |        | ectly  |        |  of pa |        |     th |
|        |        |        | used   |        | ckage  |        | is     |
|        |        |        | to     |        | separa |        |     cl |
|        |        |        | split  |        | tor (f |        | ass    |
|        |        |        | packag |        | ix)    |        |     in |
|        |        |        | e      |        |        |        |     th |
|        |        |        | naming |        | \      |        | e      |
|        |        |        |        |        |        |        |     pr |
|        |        |        | **Fix* |        |        |        | oject  |
|        |        |        | *:     |        |        |        |        |
|        |        |        | fixing |        |        |        |        |
|        |        |        | all    |        |        |        |        |
|        |        |        | nodes  |        |        |        |        |
|        |        |        | in AST |        |        |        |        |
|        |        |        | and    |        |        |        |        |
|        |        |        | the    |        |        |        |        |
|        |        |        | packag |        |        |        |        |
|        |        |        | e      |        |        |        |        |
|        |        |        | name   |        |        |        |        |
|        |        |        | to     |        |        |        |        |
|        |        |        | remove |        |        |        |        |
|        |        |        | all    |        |        |        |        |
|        |        |        | unders |        |        |        |        |
|        |        |        | cores  |        |        |        |        |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 1      | [1.2]{ |     OB | **Chec | yes    |     Id | [no]{} | 1.  Re |
|        | }      | JECT_N | k**:   |        | entifi |        | cursiv |
|        |        | AME_IN | warns  |        | erNami |        | ely    |
|        |        | CORREC | if the |        | ngWarn |        |     up |
|        |        | T      | object |        | Test   |        | date   |
|        |        |        | [does  |        |        |        |     us |
|        |        |        | not    |        |    che |        | ages   |
|        |        |        | match  |        | ck cas |        |     of |
|        |        |        | Pascal |        | e for  |        |     th |
|        |        |        | case   |        | object |        | is     |
|        |        |        | ]{}\   |        |  (chec |        |     cl |
|        |        |        | [(]{}[ |        | k - ne |        | ass    |
|        |        |        | "(\[A- |        | gative |        |     in |
|        |        |        | Z\]\[a |        | )      |        |     th |
|        |        |        | -z0-9\ |        |        |        | e      |
|        |        |        | ]+)+"] |        |     Id |        |     pr |
|        |        |        | {style |        | entifi |        | oject  |
|        |        |        | ="colo |        | erNami |        |        |
|        |        |        | r: rgb |        | ngFixT |        |        |
|        |        |        | (106,1 |        | est    |        |        |
|        |        |        | 35,89) |        |        |        |        |
|        |        |        | ;"}[)] |        |    inc |        |        |
|        |        |        | {}     |        | orrect |        |        |
|        |        |        |        |        |  objec |        |        |
|        |        |        | **Fix* |        | t name |        |        |
|        |        |        | *:     |        |  (fix) |        |        |
|        |        |        | [fixin |        |        |        |        |
|        |        |        | g      |        | \      |        |        |
|        |        |        | the    |        |        |        |        |
|        |        |        | case   |        |        |        |        |
|        |        |        | in the |        |        |        |        |
|        |        |        | same   |        |        |        |        |
|        |        |        | way as |        |        |        |        |
|        |        |        | for    |        |        |        |        |
|        |        |        | classe |        |        |        |        |
|        |        |        | s]{}   |        |        |        |        |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 1      | [1.2]{ |     VA | **Chec | \      |     Id | [no]{} | -      |
|        | }      | RIABLE | k**:   |        | entifi |        |        |
|        |        | _NAME_ | warns  |        | erNami |        |        |
|        |        | INCORR | if the |        | ngWarn |        |        |
|        |        | ECT_FO | name   |        | Test   |        |        |
|        |        | RMAT   | of     |        |        |        |        |
|        |        |        | variab |        |   chec |        |        |
|        |        |        | le     |        | k iden |        |        |
|        |        |        | is not |        | tifier |        |        |
|        |        |        | in     |        | s case |        |        |
|        |        |        | lowerC |        |  forma |        |        |
|        |        |        | amelCa |        | t (che |        |        |
|        |        |        | se     |        | ck - n |        |        |
|        |        |        | or     |        | egativ |        |        |
|        |        |        | contai |        | e)     |        |        |
|        |        |        | ns     |        |        |        |        |
|        |        |        | non-AS |        |        |        |        |
|        |        |        | CII    |        |        |        |        |
|        |        |        | letter |        |        |        |        |
|        |        |        | s      |        |        |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        | **Fix* |        |        |        |        |
|        |        |        | *:     |        |        |        |        |
|        |        |        | fixing |        |        |        |        |
|        |        |        | the    |        |        |        |        |
|        |        |        | case   |        |        |        |        |
|        |        |        | format |        |        |        |        |
|        |        |        | to     |        |        |        |        |
|        |        |        | lowerC |        |        |        |        |
|        |        |        | amelCa |        |        |        |        |
|        |        |        | se     |        |        |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        | \      |        |        |        |        |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 1      | [1.7]{ |     VA | **Chec | no     |     Id | [no]{} | 1.  Re |
|        | }      | RIABLE | k**:   |        | entifi |        | cursiv |
|        |        | _NAME_ | warns  |        | erNami |        | ely    |
|        |        | INCORR | if     |        | ngWarn |        |     up |
|        |        | ECT    | variab |        | Test   |        | date   |
|        |        |        | le     |        |        |        |     us |
|        |        |        | contai |        |   chec |        | ages   |
|        |        |        | ns     |        | k iden |        |     of |
|        |        |        | one    |        | tifier |        |     th |
|        |        |        | single |        | s case |        | is     |
|        |        |        | letter |        |  forma |        |     cl |
|        |        |        | ,      |        | t (che |        | ass    |
|        |        |        | only   |        | ck - n |        |     in |
|        |        |        | except |        | egativ |        |     th |
|        |        |        | ions   |        | e)     |        | e      |
|        |        |        | are    |        |        |        |     pr |
|        |        |        | fixed  |        |        |        | oject  |
|        |        |        | names  |        |        |        | 2.  Ma |
|        |        |        | that   |        |        |        | ke     |
|        |        |        | used   |        |        |        |     ex |
|        |        |        | in     |        |        |        | ceptio |
|        |        |        | indust |        |        |        | ns     |
|        |        |        | ry     |        |        |        |     co |
|        |        |        | like   |        |        |        | nfigur |
|        |        |        | {i, j} |        |        |        | able   |
|        |        |        |        |        |        |        |        |
|        |        |        | **Fix* |        |        |        |        |
|        |        |        | *:     |        |        |        |        |
|        |        |        | no fix |        |        |        |        |
|        |        |        | as we  |        |        |        |        |
|        |        |        | are    |        |        |        |        |
|        |        |        | not    |        |        |        |        |
|        |        |        | able   |        |        |        |        |
|        |        |        | to     |        |        |        |        |
|        |        |        | imagin |        |        |        |        |
|        |        |        | e      |        |        |        |        |
|        |        |        | good   |        |        |        |        |
|        |        |        | name   |        |        |        |        |
|        |        |        | by     |        |        |        |        |
|        |        |        | machin |        |        |        |        |
|        |        |        | e      |        |        |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        | \      |        |        |        |        |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 1      | [1.6]{ |     CO | **Chec | yes    |     Id | [no]{} | 1.  Re |
|        | }      | NSTANT | k**:   |        | entifi |        | cursiv |
|        |        | _UPPER | warns  |        | erNami |        | ely    |
|        |        | CASE   | if     |        | ngWarn |        |     up |
|        |        |        | CONSTA |        | Test   |        | date   |
|        |        |        | NT     |        |        |        |     us |
|        |        |        | (treat |        |   chec |        | ages   |
|        |        |        | ed     |        | k iden |        |     of |
|        |        |        | as     |        | tifier |        |     th |
|        |        |        | const  |        | s case |        | is     |
|        |        |        | val    |        |  forma |        |     id |
|        |        |        | from   |        | t (che |        | entifi |
|        |        |        | compan |        | ck - n |        | er     |
|        |        |        | ion    |        | egativ |        |     in |
|        |        |        | object |        | e)     |        |     th |
|        |        |        | or     |        |        |        | e      |
|        |        |        | class  |        | \      |        |     pr |
|        |        |        | level) |        |        |        | oject  |
|        |        |        | is in  |        |        |        |        |
|        |        |        | non    |        |        |        |        |
|        |        |        | UPPER\ |        |        |        |        |
|        |        |        | _SNAKE |        |        |        |        |
|        |        |        | \_CASE |        |        |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        | **Fix* |        |        |        |        |
|        |        |        | *:     |        |        |        |        |
|        |        |        | name   |        |        |        |        |
|        |        |        | is     |        |        |        |        |
|        |        |        | change |        |        |        |        |
|        |        |        | d      |        |        |        |        |
|        |        |        | to     |        |        |        |        |
|        |        |        | UPPER\ |        |        |        |        |
|        |        |        | _SNAKE |        |        |        |        |
|        |        |        | \_CASE |        |        |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        | \      |        |        |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        | \      |        |        |        |        |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 1      | 1.5    |     VA | **Chec | no     |     Id | [no]{} | 1.  ma |
|        |        | RIABLE | k**:   |        | entifi |        | y      |
|        |        | _HAS_P | warns  |        | erNami |        |     be |
|        |        | REFIX  | if     |        | ngWarn |        |     we |
|        |        |        | [varia |        | Test   |        |     ca |
|        |        |        | ble    |        |        |        | n      |
|        |        |        | has    |        |   chec |        |     fi |
|        |        |        | prefix |        | king t |        | x      |
|        |        |        | (like  |        | hat th |        |     it |
|        |        |        | mVaria |        | ere sh |        | ,      |
|        |        |        | ble    |        | ould b |        |     bu |
|        |        |        | or     |        | e no p |        | t      |
|        |        |        | M\_VAR |        | refixe |        |     I  |
|        |        |        | IABLE) |        | s      |        |     do |
|        |        |        | ,      |        |        |        |     no |
|        |        |        | genera |        |   in v |        | t      |
|        |        |        | lly    |        | ariabl |        |     se |
|        |        |        | it is  |        | e name |        | e      |
|        |        |        | a bad  |        |        |        |     an |
|        |        |        | code   |        |        |        | y      |
|        |        |        | style  |        |        |        |     se |
|        |        |        | (Andro |        |        |        | nse    |
|        |        |        | id     |        |        |        |     fo |
|        |        |        | - is   |        |        |        | r      |
|        |        |        | the    |        |        |        |     it |
|        |        |        | only   |        |        |        |        |
|        |        |        | except |        |        |        |        |
|        |        |        | ion]{s |        |        |        |        |
|        |        |        | tyle=" |        |        |        |        |
|        |        |        | color: |        |        |        |        |
|        |        |        |  rgb(0 |        |        |        |        |
|        |        |        | ,0,0); |        |        |        |        |
|        |        |        | "}     |        |        |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        | [**Fix |        |        |        |        |
|        |        |        | **:    |        |        |        |        |
|        |        |        | [no    |        |        |        |        |
|        |        |        | fix as |        |        |        |        |
|        |        |        | we are |        |        |        |        |
|        |        |        | not    |        |        |        |        |
|        |        |        | able   |        |        |        |        |
|        |        |        | to     |        |        |        |        |
|        |        |        | imagin |        |        |        |        |
|        |        |        | e      |        |        |        |        |
|        |        |        | good   |        |        |        |        |
|        |        |        | name   |        |        |        |        |
|        |        |        | by     |        |        |        |        |
|        |        |        | machin |        |        |        |        |
|        |        |        | e]{}]{ |        |        |        |        |
|        |        |        | style= |        |        |        |        |
|        |        |        | "color |        |        |        |        |
|        |        |        | : rgb( |        |        |        |        |
|        |        |        | 0,0,0) |        |        |        |        |
|        |        |        | ;"}    |        |        |        |        |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 1      | 1.2    |     ID | **Chec | no     |     Id | [no]{} | 1.  Ma |
|        |        | ENTIFI | k**:   |        | entifi |        | y      |
|        |        | ER_LEN | identi |        | erNami |        |     be |
|        |        | GTH    | fier   |        | ngWarn |        |     ma |
|        |        |        | length |        | Test   |        | ke     |
|        |        |        | should |        |        |        |     th |
|        |        |        | be in  |        |    che |        | is     |
|        |        |        | range  |        | ck var |        |     ru |
|        |        |        | \[2,64 |        | iable  |        | le     |
|        |        |        | \]     |        | length |        |     co |
|        |        |        | except |        |  (chec |        | nfigur |
|        |        |        | [names |        | k - ne |        | able   |
|        |        |        | that   |        | gative |        |     (l |
|        |        |        | used   |        | )      |        | ength) |
|        |        |        | in     |        |        |        | \      |
|        |        |        | indust |        |        |        |     \  |
|        |        |        | ry     |        |        |        |        |
|        |        |        | like   |        |        |        |        |
|        |        |        | {i,    |        |        |        |        |
|        |        |        | j}]{}  |        |        |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        | **Fix* |        |        |        |        |
|        |        |        | *:     |        |        |        |        |
|        |        |        | [no    |        |        |        |        |
|        |        |        | fix as |        |        |        |        |
|        |        |        | we are |        |        |        |        |
|        |        |        | not    |        |        |        |        |
|        |        |        | able   |        |        |        |        |
|        |        |        | to     |        |        |        |        |
|        |        |        | imagin |        |        |        |        |
|        |        |        | e      |        |        |        |        |
|        |        |        | good   |        |        |        |        |
|        |        |        | name   |        |        |        |        |
|        |        |        | by     |        |        |        |        |
|        |        |        | machin |        |        |        |        |
|        |        |        | e]{sty |        |        |        |        |
|        |        |        | le="co |        |        |        |        |
|        |        |        | lor: r |        |        |        |        |
|        |        |        | gb(0,0 |        |        |        |        |
|        |        |        | ,0);"} |        |        |        |        |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 1      | 1.4    |     EN | **Chec | yes    |     Id | [no]{} | 1.  Re |
|        |        | UM_VAL | k**:   |        | entifi |        | cursiv |
|        |        | UE     | [      |        | erNami |        | ely    |
|        |        |        | warns  |        | ngWarn |        |     up |
|        |        |        | if     |        | Test   |        | date   |
|        |        |        | enum   |        |        |        |     us |
|        |        |        | value  |        |   chec |        | ages   |
|        |        |        | is in  |        | k case |        |     of |
|        |        |        | non    |        |  for e |        |     th |
|        |        |        | UPPER\ |        | num va |        | is     |
|        |        |        | _SNAKE |        | lues ( |        |     id |
|        |        |        | \_CASE |        | check  |        | entifi |
|        |        |        | ]{}    |        | - nega |        | er     |
|        |        |        |        |        | tive)  |        |     in |
|        |        |        | **Fix* |        |        |        |     th |
|        |        |        | *:     |        |     Id |        | e      |
|        |        |        | automa |        | entifi |        |     pr |
|        |        |        | ticall |        | erNami |        | oject\ |
|        |        |        | y      |        | ngFixT |        |     \  |
|        |        |        | conver |        | est    |        |        |
|        |        |        | ting   |        |        |        |        |
|        |        |        | case   |        |   inco |        |        |
|        |        |        | to     |        | rrect  |        |        |
|        |        |        | UPPER\ |        | enum v |        |        |
|        |        |        | _SNAKE |        | alues  |        |        |
|        |        |        | \_CASE |        | case ( |        |        |
|        |        |        |        |        | fix)   |        |        |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 1      | 1.2    |     GE | **Chec | [yes]{ |     Id | [no]{} | 1.  Re |
|        |        | NERIC_ | k**:   | }      | entifi |        | cursiv |
|        |        | NAME   | [warns |        | erNami |        | ely    |
|        |        |        | if     |        | ngWarn |        |     up |
|        |        |        | generi |        | Test   |        | date   |
|        |        |        | c      |        |        |        |     us |
|        |        |        | name   |        |   gene |        | ages   |
|        |        |        | contai |        | ric cl |        |     of |
|        |        |        | ns     |        | ass -  |        |     th |
|        |        |        | more   |        | single |        | is     |
|        |        |        | than 1 |        |  capit |        |     id |
|        |        |        | letter |        | al let |        | entifi |
|        |        |        | (capit |        | ter,   |        | er     |
|        |        |        | al).   |        |        |        |     in |
|        |        |        | It can |        |   can  |        |     th |
|        |        |        | be     |        | be fol |        | e      |
|        |        |        | follow |        | lowed  |        |     pr |
|        |        |        | ed     |        | by a n |        | oject  |
|        |        |        | by     |        | umber  |        |        |
|        |        |        | number |        | (check |        |        |
|        |        |        | s,     |        |  - neg |        |        |
|        |        |        | exampl |        | ative1 |        |        |
|        |        |        | e:     |        | )      |        |        |
|        |        |        | T12,   |        |        |        |        |
|        |        |        | T]{sty |        |        |        |        |
|        |        |        | le="co |        |   gene |        |        |
|        |        |        | lor: r |        | ric cl |        |        |
|        |        |        | gb(0,0 |        | ass -  |        |        |
|        |        |        | ,0);"} |        | single |        |        |
|        |        |        |        |        |  capit |        |        |
|        |        |        | **Fix* |        | al let |        |        |
|        |        |        | *:     |        | ter,   |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |   can  |        |        |
|        |        |        |        |        | be fol |        |        |
|        |        |        |        |        | lowed  |        |        |
|        |        |        |        |        | by a n |        |        |
|        |        |        |        |        | umber  |        |        |
|        |        |        |        |        | (check |        |        |
|        |        |        |        |        |  - neg |        |        |
|        |        |        |        |        | ative2 |        |        |
|        |        |        |        |        | )      |        |        |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 1      | 1.5    |     FU | **Chec | [yes]{ |     Me | [no]{} | 1.  Re |
|        |        | NCTION | k**:   | }      | thodNa |        | cursiv |
|        |        | _NAME_ | [funct |        | mingWa |        | ely    |
|        |        | INCORR | ion/me |        | rnTest |        |     up |
|        |        | ECT_CA | thod   |        |        |        | date   |
|        |        | SE     | name   |        |    met |        |     us |
|        |        |        | should |        | hod na |        | ages   |
|        |        |        | be in  |        | me inc |        |     of |
|        |        |        | lowerC |        | orrect |        |     th |
|        |        |        | amelCa |        | , part |        | is     |
|        |        |        | se:]{s |        |  1     |        |     fu |
|        |        |        | tyle=" |        |        |        | nction |
|        |        |        | color: |        |    met |        |     in |
|        |        |        |  rgb(0 |        | hod na |        |     th |
|        |        |        | ,0,0); |        | me inc |        | e      |
|        |        |        | "}     |        | orrect |        |     pr |
|        |        |        |        |        | , part |        | oject  |
|        |        |        | **Fix* |        |  2     |        |        |
|        |        |        | *:     |        |        |        |        |
|        |        |        |        |        |    met |        |        |
|        |        |        |        |        | hod na |        |        |
|        |        |        |        |        | me inc |        |        |
|        |        |        |        |        | orrect |        |        |
|        |        |        |        |        | , part |        |        |
|        |        |        |        |        |  3     |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |    met |        |        |
|        |        |        |        |        | hod na |        |        |
|        |        |        |        |        | me inc |        |        |
|        |        |        |        |        | orrect |        |        |
|        |        |        |        |        | , part |        |        |
|        |        |        |        |        |  4     |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |    met |        |        |
|        |        |        |        |        | hod na |        |        |
|        |        |        |        |        | me inc |        |        |
|        |        |        |        |        | orrect |        |        |
|        |        |        |        |        | , part |        |        |
|        |        |        |        |        |  5     |        |        |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 1      | 1.5    |     FU | **Chec | [yes]{ |     Me | [no]{} | 1.  Re |
|        |        | NCTION | k**:   | }      | thodNa |        | cursiv |
|        |        | _BOOLE | functi |        | mingWa |        | ely    |
|        |        | AN_PRE | ons/me |        | rnTest |        |     up |
|        |        | FIX    | thods  |        |        |        | date   |
|        |        |        | that   |        |    boo |        |     us |
|        |        |        | return |        | lean m |        | ages   |
|        |        |        | boolea |        | ethod  |        |     of |
|        |        |        | n      |        | name i |        |     th |
|        |        |        | should |        | ncorre |        | is     |
|        |        |        | have   |        | ct     |        |     [f |
|        |        |        | specia |        |        |        | unctio |
|        |        |        | l      |        |        |        | n]{}   |
|        |        |        | prefix |        |        |        |     in |
|        |        |        | like   |        |        |        |     th |
|        |        |        | "is/sh |        |        |        | e      |
|        |        |        | ould/e |        |        |        |     pr |
|        |        |        | .t.c"  |        |        |        | oject  |
|        |        |        |        |        |        |        | 2.  Ag |
|        |        |        | **Fix* |        |        |        | gressi |
|        |        |        | *:     |        |        |        | ve     |
|        |        |        |        |        |        |        |     fi |
|        |        |        |        |        |        |        | x -    |
|        |        |        |        |        |        |        |     wh |
|        |        |        |        |        |        |        | at     |
|        |        |        |        |        |        |        |     if |
|        |        |        |        |        |        |        |     ne |
|        |        |        |        |        |        |        | w      |
|        |        |        |        |        |        |        |     na |
|        |        |        |        |        |        |        | me     |
|        |        |        |        |        |        |        |     wi |
|        |        |        |        |        |        |        | ll     |
|        |        |        |        |        |        |        |     no |
|        |        |        |        |        |        |        | t      |
|        |        |        |        |        |        |        |     be |
|        |        |        |        |        |        |        |     va |
|        |        |        |        |        |        |        | lid\   |
|        |        |        |        |        |        |        |     \  |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 1      | 1.2    |     FI | **Chec | [no]{} | \      | [no]{} | 1.  Ex |
|        |        | LE_NAM | k**:   |        |        |        | tensio |
|        |        | E_INCO | warns  |        |        |        | ns     |
|        |        | RRECT  | if     |        |        |        |     sh |
|        |        |        | file   |        |        |        | ould   |
|        |        |        | name   |        |        |        |     be |
|        |        |        | does   |        |        |        |     co |
|        |        |        | not    |        |        |        | nfigur |
|        |        |        | have   |        |        |        | able   |
|        |        |        | extens |        |        |        | 2.  It |
|        |        |        | ion    |        |        |        |     ca |
|        |        |        | .kt/.k |        |        |        | n      |
|        |        |        | ts     |        |        |        |     be |
|        |        |        |        |        |        |        |     ag |
|        |        |        | **Fix* |        |        |        | gressi |
|        |        |        | *:     |        |        |        | vely   |
|        |        |        | no     |        |        |        |     au |
|        |        |        |        |        |        |        | tofixe |
|        |        |        |        |        |        |        | d      |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 1      | 1.2    |     FI | **Chec | [no]{} | \      | no     | 1.  Pr |
|        |        | LE_NAM | k**:   |        |        |        | obably |
|        |        | E_MATC | warns  |        |        |        |     it |
|        |        | H_CLAS |        |        |        |        |     ca |
|        |        | S      | **Fix* |        |        |        | n      |
|        |        |        | *:     |        |        |        |     be |
|        |        |        | no     |        |        |        |     au |
|        |        |        |        |        |        |        | tofixe |
|        |        |        |        |        |        |        | d,     |
|        |        |        |        |        |        |        |     bu |
|        |        |        |        |        |        |        | t      |
|        |        |        |        |        |        |        |     it |
|        |        |        |        |        |        |        |     wi |
|        |        |        |        |        |        |        | ll     |
|        |        |        |        |        |        |        |     be |
|        |        |        |        |        |        |        |     ag |
|        |        |        |        |        |        |        | gressi |
|        |        |        |        |        |        |        | ve     |
|        |        |        |        |        |        |        |     fi |
|        |        |        |        |        |        |        | x      |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 1      | 1.2    |     EX | **Chec | yes    |     Id | no     | 1.  Ne |
|        |        | CEPTIO | k**:   |        | entifi |        | ed     |
|        |        | N_SUFF | warns  |        | erNami |        |     to |
|        |        | IX     | if     |        | ngWarn |        |     ad |
|        |        |        | class  |        | Test   |        | d      |
|        |        |        | that   |        |        |        |     te |
|        |        |        | extend |        |    che |        | sts    |
|        |        |        | s      |        | ck exc |        |     fo |
|        |        |        | any    |        | eption |        | r      |
|        |        |        | Except |        |  case  |        |     th |
|        |        |        | ion    |        | and su |        | is     |
|        |        |        | class  |        | ffix   |        |        |
|        |        |        | does   |        |        |        |        |
|        |        |        | not    |        |    (wi |        |        |
|        |        |        | have   |        | th typ |        |        |
|        |        |        | Except |        | e call |        |        |
|        |        |        | ion    |        |  entry |        |        |
|        |        |        | suffix |        | ) - ne |        |        |
|        |        |        |        |        | gative |        |        |
|        |        |        | **Fix* |        |        |        |        |
|        |        |        | *:     |        |    che |        |        |
|        |        |        | Adding |        | ck exc |        |        |
|        |        |        | suffix |        | eption |        |        |
|        |        |        | "Excep |        |  case  |        |        |
|        |        |        | tion"  |        | and su |        |        |
|        |        |        | to a   |        | ffix   |        |        |
|        |        |        | class  |        |        |        |        |
|        |        |        | name   |        |    (on |        |        |
|        |        |        |        |        | ly par |        |        |
|        |        |        |        |        | ent na |        |        |
|        |        |        |        |        | me inh |        |        |
|        |        |        |        |        | eritan |        |        |
|        |        |        |        |        | ce) -  |        |        |
|        |        |        |        |        | negati |        |        |
|        |        |        |        |        | ve     |        |        |
                                                                       
+--------+--------+--------+--------+--------+--------+--------+--------+
| 2      | 2.1    |     MI | **Chec | no     |     Kd | no     | 1.  Su |
|        |        | SSING_ | k**:   |        | ocWarn |        | pport  |
|        |        | KDOC_T | warns  |        | Test   |        |     ex |
|        |        | OP_LEV | on     |        |        |        | tensio |
|        |        | EL     | file   |        |   all  |        | n      |
|        |        |        | level  |        | public |        |     fo |
|        |        |        | intern |        |  class |        | r      |
|        |        |        | al     |        | es sho |        |     se |
|        |        |        | or     |        | uld be |        | tters/ |
|        |        |        | public |        |  docum |        | getter |
|        |        |        | class  |        | ented  |        | s      |
|        |        |        | or     |        | with K |        | 2.  Su |
|        |        |        | functi |        | Doc    |        | pport  |
|        |        |        | on     |        |        |        |     ex |
|        |        |        | has    |        |   all  |        | tensio |
|        |        |        | missin |        | intern |        | n      |
|        |        |        | g      |        | al cla |        |     fo |
|        |        |        | KDoc   |        | sses s |        | r      |
|        |        |        |        |        | hould  |        |     me |
|        |        |        | **Fix* |        | be doc |        | thod   |
|        |        |        | *:     |        | umente |        |     "o |
|        |        |        | no     |        | d with |        | verrid |
|        |        |        |        |        |  KDoc  |        | e"     |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |   all  |        |        |
|        |        |        |        |        | intern |        |        |
|        |        |        |        |        | al and |        |        |
|        |        |        |        |        |  publi |        |        |
|        |        |        |        |        | c func |        |        |
|        |        |        |        |        | tions  |        |        |
|        |        |        |        |        | on top |        |        |
|        |        |        |        |        | -level |        |        |
|        |        |        |        |        |  shoul |        |        |
|        |        |        |        |        | d      |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |     be |        |        |
|        |        |        |        |        |  docum |        |        |
|        |        |        |        |        | ented  |        |        |
|        |        |        |        |        | with K |        |        |
|        |        |        |        |        | doc    |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |   all  |        |        |
|        |        |        |        |        | intern |        |        |
|        |        |        |        |        | al and |        |        |
|        |        |        |        |        |  publi |        |        |
|        |        |        |        |        | c func |        |        |
|        |        |        |        |        | tions  |        |        |
|        |        |        |        |        | on top |        |        |
|        |        |        |        |        | -level |        |        |
|        |        |        |        |        |  shoul |        |        |
|        |        |        |        |        | d be   |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |     do |        |        |
|        |        |        |        |        | cument |        |        |
|        |        |        |        |        | ed wit |        |        |
|        |        |        |        |        | h Kdoc |        |        |
|        |        |        |        |        |  (posi |        |        |
|        |        |        |        |        | tive c |        |        |
|        |        |        |        |        | ase)   |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |   posi |        |        |
|        |        |        |        |        | tive K |        |        |
|        |        |        |        |        | doc ca |        |        |
|        |        |        |        |        | se wit |        |        |
|        |        |        |        |        | h priv |        |        |
|        |        |        |        |        | ate cl |        |        |
|        |        |        |        |        | ass    |        |        |
                                                                       
+--------+--------+--------+--------+--------+--------+--------+--------+
| 2      | 2.1    |     MI | **Chec | no     |     Kd | no     | 1.  Ma |
|        |        | SSING_ | k**:   |        | ocWarn |        | y      |
|        |        | KDOC_C | warns  |        | Test   |        |     be |
|        |        | LASS_E | if     |        |        |        |     ne |
|        |        | LEMENT | access |        |   Kdoc |        | ed     |
|        |        | S      | ible   |        |  shoul |        |     to |
|        |        |        | intern |        | d pres |        |     ad |
|        |        |        | al     |        | ent fo |        | d      |
|        |        |        | elemen |        | r each |        |     ex |
|        |        |        | ts     |        |  class |        | ceptio |
|        |        |        | (prote |        |  eleme |        | n      |
|        |        |        | cted,  |        | nt     |        |     ca |
|        |        |        | public |        |        |        | ses    |
|        |        |        | ,      |        |   Kdoc |        |     fo |
|        |        |        | intern |        |  shoul |        | r      |
|        |        |        | al)    |        | d pres |        |     se |
|        |        |        | in a   |        | ent fo |        | tters  |
|        |        |        | class  |        | r each |        |     an |
|        |        |        | are    |        |  class |        | d      |
|        |        |        | not    |        |  eleme |        |     ge |
|        |        |        | docume |        | nt (po |        | tters. |
|        |        |        | nted   |        | sitive |        |     Th |
|        |        |        |        |        | )      |        | ere    |
|        |        |        | **Fix* |        |        |        |     is |
|        |        |        | *:     |        |        |        |     no |
|        |        |        | no     |        |        |        |     se |
|        |        |        |        |        |        |        | nse    |
|        |        |        |        |        |        |        |     in |
|        |        |        |        |        |        |        |     ad |
|        |        |        |        |        |        |        | ding   |
|        |        |        |        |        |        |        |     KD |
|        |        |        |        |        |        |        | oc     |
|        |        |        |        |        |        |        |     to |
|        |        |        |        |        |        |        |     th |
|        |        |        |        |        |        |        | em.    |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 2      | 2.2    |     KD | **Chec | yes    |     Kd |     no | 1.  Sh |
|        |        | OC_WIT | k**:   |        | ocSign |        | ould   |
|        |        | HOUT_P | warns  |        | atureT |        |     al |
|        |        | ARAM_T | if     |        | est    |        | so     |
|        |        | AG     | access |        |        |        |     ma |
|        |        |        | ible   |        |        |        | ke     |
|        |        |        | method |        |   Acce |        |     se |
|        |        |        | has    |        | ssible |        | parate |
|        |        |        | parame |        |  metho |        |     fi |
|        |        |        | ters   |        | ds wit |        | x,     |
|        |        |        | and    |        | h para |        |     ev |
|        |        |        | they   |        | meters |        | en     |
|        |        |        | are    |        | , retu |        |     if |
|        |        |        | not    |        | rn typ |        |     th |
|        |        |        | docume |        | e and  |        | ere    |
|        |        |        | nted   |        | throws |        |     is |
|        |        |        | in     |        |        |        |     al |
|        |        |        | KDoc   |        |        |        | ready  |
|        |        |        |        |        |      s |        |     so |
|        |        |        | **Fix* |        | hould  |        | me     |
|        |        |        | *:     |        | have p |        |     Kd |
|        |        |        | If     |        | roper  |        | oc     |
|        |        |        | access |        | KDoc ( |        |     in |
|        |        |        | ible   |        | positi |        |     pl |
|        |        |        | method |        | ve exa |        | ace    |
|        |        |        | has no |        | mple)  |        |        |
|        |        |        | KDoc,  |        |        |        |        |
|        |        |        | KDoc   |        |        |        |        |
|        |        |        | templa |        |   Warn |        |        |
|        |        |        | te     |        | ing sh |        |        |
|        |        |        | is     |        | ould n |        |        |
|        |        |        | added  |        | ot be  |        |        |
|        |        |        |        |        | trigge |        |        |
|        |        |        |        |        | red fo |        |        |
|        |        |        |        |        | r priv |        |        |
|        |        |        |        |        | ate fu |        |        |
|        |        |        |        |        | nction |        |        |
|        |        |        |        |        | s      |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |   Empt |        |        |
|        |        |        |        |        | y para |        |        |
|        |        |        |        |        | meter  |        |        |
|        |        |        |        |        | list s |        |        |
|        |        |        |        |        | hould  |        |        |
|        |        |        |        |        | not tr |        |        |
|        |        |        |        |        | igger  |        |        |
|        |        |        |        |        | warnin |        |        |
|        |        |        |        |        | g abou |        |        |
|        |        |        |        |        | t @par |        |        |
|        |        |        |        |        | am     |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |   All  |        |        |
|        |        |        |        |        | method |        |        |
|        |        |        |        |        | s with |        |        |
|        |        |        |        |        |  param |        |        |
|        |        |        |        |        | eters  |        |        |
|        |        |        |        |        | should |        |        |
|        |        |        |        |        |  have  |        |        |
|        |        |        |        |        | @param |        |        |
|        |        |        |        |        |  KDoc  |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |     fo |        |        |
|        |        |        |        |        | r each |        |        |
|        |        |        |        |        |  param |        |        |
|        |        |        |        |        | eter   |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |   Rule |        |        |
|        |        |        |        |        |  shoul |        |        |
|        |        |        |        |        | d sugg |        |        |
|        |        |        |        |        | est KD |        |        |
|        |        |        |        |        | oc tem |        |        |
|        |        |        |        |        | plate  |        |        |
|        |        |        |        |        | for mi |        |        |
|        |        |        |        |        | ssing  |        |        |
|        |        |        |        |        | KDocs  |        |        |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 2      | 2.2    |     KD | **Chec | yes    |     Kd | \      | 1.  Sh |
|        |        | OC_WIT | k**:   |        | ocSign |        | ould   |
|        |        | HOUT_R | warns  |        | atureT |        |     al |
|        |        | ETURN_ | if     |        | est    |        | so     |
|        |        | TAG    | access |        |        |        |     ma |
|        |        |        | ible   |        |        |        | ke     |
|        |        |        | method |        |   All  |        |     [s |
|        |        |        | has    |        | method |        | eparat |
|        |        |        | explic |        | s with |        | e      |
|        |        |        | it     |        |  expli |        |     ]{ |
|        |        |        | return |        | cit re |        | }fix,  |
|        |        |        | type   |        | turn t |        |     ev |
|        |        |        | they   |        | ype ex |        | en     |
|        |        |        | it is  |        | cludin |        |     if |
|        |        |        | not    |        | g Unit |        |     th |
|        |        |        | docume |        |        |        | ere    |
|        |        |        | nted   |        |        |        |     is |
|        |        |        | in     |        |     sh |        |     al |
|        |        |        | KDoc   |        | ould h |        | ready  |
|        |        |        |        |        | ave @r |        |     so |
|        |        |        | **Fix* |        | eturn  |        | me     |
|        |        |        | *:     |        | KDoc   |        |     Kd |
|        |        |        | If     |        |        |        | oc     |
|        |        |        | access |        |        |        |     in |
|        |        |        | ible   |        |        |        |     pl |
|        |        |        | method |        |        |        | ace    |
|        |        |        | has no |        |        |        |        |
|        |        |        | KDoc,  |        |        |        |        |
|        |        |        | KDoc   |        |        |        |        |
|        |        |        | templa |        |        |        |        |
|        |        |        | te     |        |        |        |        |
|        |        |        | is     |        |        |        |        |
|        |        |        | added  |        |        |        |        |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 2      | 2.2    |     KD | **Chec | yes    |     Kd | \      | 1.  Sh |
|        |        | OC_WIT | k**:   |        | ocSign |        | ould   |
|        |        | HOUT_T | warns  |        | atureT |        |     al |
|        |        | HROWS_ | if     |        | est    |        | so     |
|        |        | TAG    | access |        |        |        |     ma |
|        |        |        | ible   |        |        |        | ke     |
|        |        |        | method |        |   All  |        |     se |
|        |        |        | has    |        | method |        | parate |
|        |        |        | throw  |        | s with |        |     fi |
|        |        |        | keywor |        |  throw |        | x,     |
|        |        |        | d      |        |  in me |        |     ev |
|        |        |        | and it |        | thod b |        | en     |
|        |        |        | is not |        | ody sh |        |     if |
|        |        |        | docume |        | ould h |        |     th |
|        |        |        | nted   |        | ave    |        | ere    |
|        |        |        | in     |        |        |        |     is |
|        |        |        | KDoc   |        |        |        |     al |
|        |        |        |        |        |     @t |        | ready  |
|        |        |        | **Fix* |        | hrows  |        |     so |
|        |        |        | *:     |        | KDoc,  |        | me     |
|        |        |        | If     |        | throw  |        |     Kd |
|        |        |        | access |        | in com |        | oc     |
|        |        |        | ible   |        | ments  |        |     in |
|        |        |        | method |        | is ign |        |     pl |
|        |        |        | has no |        | ored   |        | ace    |
|        |        |        | KDoc,  |        |        |        |        |
|        |        |        | KDoc   |        |        |        |        |
|        |        |        | templa |        |        |        |        |
|        |        |        | te     |        |        |        |        |
|        |        |        | is     |        |        |        |        |
|        |        |        | added  |        |        |        |        |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 2      | 2.3    | BLANK\ | **Chec | yes    | [[Kdoc | \      | -      |
|        |        | _LINE\ | k**:   |        | Format |        |        |
|        |        | _AFTER | warns  |        | tingTe |        |        |
|        |        | \_KDOC | if     |        | st]{st |        |        |
|        |        |        | Kdoc   |        | yle="c |        |        |
|        |        |        | is     |        | olor:  |        |        |
|        |        |        | incorr |        | rgb(0, |        |        |
|        |        |        | ectly  |        | 0,0);" |        |        |
|        |        |        | separa |        | }**\   |        |        |
|        |        |        | ted    |        | **](ht |        |        |
|        |        |        | with   |        | tps:// |        |        |
|        |        |        | newlin |        | git.hu |        |        |
|        |        |        | es     |        | awei.c |        |        |
|        |        |        |        |        | om/cod |        |        |
|        |        |        | **Fix* |        | estyle |        |        |
|        |        |        | *:     |        | /huawe |        |        |
|        |        |        | removi |        | i-ktli |        |        |
|        |        |        | ng     |        | nt/mer |        |        |
|        |        |        | incorr |        | ge_req |        |        |
|        |        |        | ect    |        | uests/ |        |        |
|        |        |        | newlin |        | 30/dif |        |        |
|        |        |        | es     |        | fs){.e |        |        |
|        |        |        | betwee |        | xterna |        |        |
|        |        |        | n      |        | l-link |        |        |
|        |        |        | Kdoc   |        | }      |        |        |
|        |        |        | and    |        | T`here |        |        |
|        |        |        | it's   |        |  shoul |        |        |
|        |        |        | declar |        | d be n |        |        |
|        |        |        | ation  |        | o blan |        |        |
|        |        |        |        |        | k line |        |        |
|        |        |        |        |        |  betwe |        |        |
|        |        |        |        |        | en kdo |        |        |
|        |        |        |        |        | c and  |        |        |
|        |        |        |        |        | it's d |        |        |
|        |        |        |        |        | eclara |        |        |
|        |        |        |        |        | tion`  |        |        |
|        |        |        |        |        | code   |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        | [KdocF |        |        |
|        |        |        |        |        | ormatt |        |        |
|        |        |        |        |        | ingFix |        |        |
|        |        |        |        |        | Test\  |        |        |
|        |        |        |        |        | T`here |        |        |
|        |        |        |        |        |  shoul |        |        |
|        |        |        |        |        | d be n |        |        |
|        |        |        |        |        | o blan |        |        |
|        |        |        |        |        | k line |        |        |
|        |        |        |        |        |  betwe |        |        |
|        |        |        |        |        | en kdo |        |        |
|        |        |        |        |        | c and  |        |        |
|        |        |        |        |        | it's d |        |        |
|        |        |        |        |        | eclara |        |        |
|        |        |        |        |        | tion c |        |        |
|        |        |        |        |        | ode`]{ |        |        |
|        |        |        |        |        | .nc    |        |        |
|        |        |        |        |        | style= |        |        |
|        |        |        |        |        | "font- |        |        |
|        |        |        |        |        | family |        |        |
|        |        |        |        |        | : mono |        |        |
|        |        |        |        |        | space; |        |        |
|        |        |        |        |        | letter |        |        |
|        |        |        |        |        | -spaci |        |        |
|        |        |        |        |        | ng: 0. |        |        |
|        |        |        |        |        | 0px;"} |        |        |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 2      | 2.3    | [KDOC\ | **Chec | no     | KdocFo | \      | \      |
|        |        | _NO\_E | k**:   |        | rmatti |        |        |
|        |        | MPTY\_ | warns  |        | ngTest |        |        |
|        |        | TAG]{s | if     |        |        |        |        |
|        |        | tyle=" | KDoc   |        | Kdoc   |        |        |
|        |        | color: | tags   |        | tags   |        |        |
|        |        |  rgb(0 | have   |        | should |        |        |
|        |        | ,51,10 | empty  |        | not    |        |        |
|        |        | 2);"}  | conten |        | have   |        |        |
|        |        |        | t      |        | empty  |        |        |
|        |        |        |        |        | conten |        |        |
|        |        |        |        |        | t      |        |        |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 2      | 2.3    | KDOC\_ | **Chec | yes    |     Kd | \      | \      |
|        |        | WRONG\ | k**:   |        | ocForm |        |        |
|        |        | _SPACE | warns  |        | atting |        |        |
|        |        | S\_AFT | if     |        | Test   |        |        |
|        |        | ER\_TA | there  |        |        |        |        |
|        |        | G      | is     |        |        |        |        |
|        |        |        | more   |        | KDocs  |        |        |
|        |        |        | than   |        | should |        |        |
|        |        |        | one    |        |  conta |        |        |
|        |        |        | space  |        | in onl |        |        |
|        |        |        | after  |        | y one  |        |        |
|        |        |        | KDoc   |        | white  |        |        |
|        |        |        | tag    |        | space  |        |        |
|        |        |        |        |        | betwee |        |        |
|        |        |        | **Fix* |        | n tag  |        |        |
|        |        |        | *:     |        | and    |        |        |
|        |        |        | remove |        |        |        |        |
|        |        |        | s      |        |        |        |        |
|        |        |        | redund |        |   its  |        |        |
|        |        |        | ant    |        | conten |        |        |
|        |        |        | spaces |        | t (pos |        |        |
|        |        |        |        |        | itive  |        |        |
|        |        |        |        |        | exampl |        |        |
|        |        |        |        |        | e)     |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        | KDocs  |        |        |
|        |        |        |        |        | should |        |        |
|        |        |        |        |        |  conta |        |        |
|        |        |        |        |        | in onl |        |        |
|        |        |        |        |        | y one  |        |        |
|        |        |        |        |        | white  |        |        |
|        |        |        |        |        | space  |        |        |
|        |        |        |        |        | betwee |        |        |
|        |        |        |        |        | n tag  |        |        |
|        |        |        |        |        | and it |        |        |
|        |        |        |        |        | s cont |        |        |
|        |        |        |        |        | ent    |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |     Kd |        |        |
|        |        |        |        |        | ocForm |        |        |
|        |        |        |        |        | atting |        |        |
|        |        |        |        |        | FixTes |        |        |
|        |        |        |        |        | t      |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        | There  |        |        |
|        |        |        |        |        | should |        |        |
|        |        |        |        |        |  be ex |        |        |
|        |        |        |        |        | actly  |        |        |
|        |        |        |        |        | one wh |        |        |
|        |        |        |        |        | ite sp |        |        |
|        |        |        |        |        | ace af |        |        |
|        |        |        |        |        | ter ta |        |        |
|        |        |        |        |        | g name |        |        |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 2      | 2.3    | [KDOC\ | **Chec | yes    |     Kd | \      | -   En |
|        |        | _WRONG | k**:   |        | ocForm |        | sure   |
|        |        | \_TAGS | warns  |        | atting |        |     ba |
|        |        | \_ORDE | if     |        | Test   |        | sic    |
|        |        | R]{sty | basic  |        |        |        |     ta |
|        |        | le="co | KDoc   |        |        |        | gs     |
|        |        | lor: r | tags   |        | tags s |        |     ar |
|        |        | gb(0,0 | are    |        | hould  |        | e      |
|        |        | ,0);"} | not    |        | be ord |        |     at |
|        |        |        | oreder |        | ered i |        |     th |
|        |        |        | ed     |        | n KDoc |        | e      |
|        |        |        | proper |        | s (pos |        |     en |
|        |        |        | ly     |        | itive  |        | d      |
|        |        |        |        |        | exampl |        |     of |
|        |        |        | **Fix* |        | e)     |        |     KD |
|        |        |        | *:     |        |        |        | oc     |
|        |        |        | reorde |        |        |        |        |
|        |        |        | rs     |        | tags s |        |        |
|        |        |        | them   |        | hould  |        |        |
|        |        |        | \`@par |        | be ord |        |        |
|        |        |        | am\`,  |        | ered i |        |        |
|        |        |        | \`@ret |        | n KDoc |        |        |
|        |        |        | urn\`, |        | s      |        |        |
|        |        |        | \`@thr |        |        |        |        |
|        |        |        | ows\`  |        |     Kd |        |        |
|        |        |        |        |        | ocForm |        |        |
|        |        |        |        |        | atting |        |        |
|        |        |        |        |        | FixTes |        |        |
|        |        |        |        |        | t      |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        | Tags s |        |        |
|        |        |        |        |        | hould  |        |        |
|        |        |        |        |        | be ord |        |        |
|        |        |        |        |        | ered i |        |        |
|        |        |        |        |        | n KDoc |        |        |
|        |        |        |        |        | s      |        |        |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 2      | 2.3    | [KDOC\ | **Chec | yes    |     Kd | \      | \      |
|        |        | _NO\_N | k**:   |        | ocForm |        |        |
|        |        | EWLINE | if     |        | atting |        |        |
|        |        | S\_BET | there  |        | Test   |        |        |
|        |        | WEEN\_ | is     |        |        |        |        |
|        |        | BASIC\ | newlin |        |        |        |        |
|        |        | _TAGS] | e      |        | newlin |        |        |
|        |        | {style | of     |        | es are |        |        |
|        |        | ="colo | empty  |        |  not a |        |        |
|        |        | r: rgb | KDoc   |        | llowed |        |        |
|        |        | (0,0,0 | line   |        |  betwe |        |        |
|        |        | );"}   | (with  |        | en bas |        |        |
|        |        |        | leadin |        | ic tag |        |        |
|        |        |        | g      |        | s      |        |        |
|        |        |        | asteri |        |        |        |        |
|        |        |        | sk)    |        |     Kd |        |        |
|        |        |        | betwee |        | ocForm |        |        |
|        |        |        | n      |        | atting |        |        |
|        |        |        | \`@par |        | FixTes |        |        |
|        |        |        | am\`,  |        | t      |        |        |
|        |        |        | \`@ret |        |        |        |        |
|        |        |        | urn\`, |        |        |        |        |
|        |        |        | \`@thr |        | basic  |        |        |
|        |        |        | ows\`  |        | tags s |        |        |
|        |        |        | tags   |        | hould  |        |        |
|        |        |        |        |        | not ha |        |        |
|        |        |        | **Fix: |        | ve emp |        |        |
|        |        |        | **     |        | ty lin |        |        |
|        |        |        | remove |        | es bet |        |        |
|        |        |        | s      |        | ween   |        |        |
|        |        |        | line   |        |        |        |        |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 2      | 2.3    | [KDOC\ | **Chec | yes    |     Kd | \      | -   Ha |
|        |        | _NO\_N | k**:   |        | ocForm |        | ndle   |
|        |        | EWLINE | warns  |        | atting |        |     em |
|        |        | \_AFTE | if     |        | Test   |        | pty    |
|        |        | R\_SPE | specia |        |        |        |     li |
|        |        | CIAL\_ | l      |        |        |        | nes    |
|        |        | TAG]{s | tags   |        | Specia |        |     wi |
|        |        | tyle=" | \`@api |        | l tags |        | thout  |
|        |        | color: | Note\` |        |  shoul |        |     le |
|        |        |  rgb(0 | ,      |        | d have |        | ading  |
|        |        | ,0,0); | \`@imp |        |  exact |        |     as |
|        |        | "}     | lNote\ |        | ly one |        | terisk |
|        |        |        | `,     |        |  newli |        |        |
|        |        |        | \`@imp |        | ne aft |        |        |
|        |        |        | lSpec\ |        | er the |        |        |
|        |        |        | `      |        | m (pos |        |        |
|        |        |        | don't  |        | itive  |        |        |
|        |        |        | have   |        | exampl |        |        |
|        |        |        | exactl |        | e)     |        |        |
|        |        |        | y      |        |        |        |        |
|        |        |        | one    |        |        |        |        |
|        |        |        | empty  |        | Specia |        |        |
|        |        |        | line   |        | l tags |        |        |
|        |        |        | after  |        |  shoul |        |        |
|        |        |        |        |        | d have |        |        |
|        |        |        | **Fix* |        |  exact |        |        |
|        |        |        | *:     |        | ly one |        |        |
|        |        |        | remove |        |  newli |        |        |
|        |        |        | s      |        | ne aft |        |        |
|        |        |        | redund |        | er the |        |        |
|        |        |        | ant    |        | m (no  |        |        |
|        |        |        | lines  |        | line)  |        |        |
|        |        |        | or     |        |        |        |        |
|        |        |        | adds   |        |        |        |        |
|        |        |        | one    |        | Specia |        |        |
|        |        |        |        |        | l tags |        |        |
|        |        |        |        |        |  shoul |        |        |
|        |        |        |        |        | d have |        |        |
|        |        |        |        |        |  exact |        |        |
|        |        |        |        |        | ly one |        |        |
|        |        |        |        |        |  newli |        |        |
|        |        |        |        |        | ne aft |        |        |
|        |        |        |        |        | er the |        |        |
|        |        |        |        |        | m (man |        |        |
|        |        |        |        |        | y line |        |        |
|        |        |        |        |        | s)     |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |     Kd |        |        |
|        |        |        |        |        | ocForm |        |        |
|        |        |        |        |        | atting |        |        |
|        |        |        |        |        | FixTes |        |        |
|        |        |        |        |        | t      |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        | Specia |        |        |
|        |        |        |        |        | l tags |        |        |
|        |        |        |        |        |  shoul |        |        |
|        |        |        |        |        | d have |        |        |
|        |        |        |        |        |  newli |        |        |
|        |        |        |        |        | ne aft |        |        |
|        |        |        |        |        | er the |        |        |
|        |        |        |        |        | m      |        |        |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 2      | 2.3    | [KDOC\ | **Chec | yes    |     Kd | \      | -   An |
|        |        | _NO\_D | k**:   |        | ocForm |        | notati |
|        |        | EPRECA | warns  |        | atting |        | on's   |
|        |        | TED\_T | if     |        | Test   |        |     \` |
|        |        | AG]{st | \`@dep |        |        |        | replac |
|        |        | yle="c | recate |        |      ` |        | eWith\ |
|        |        | olor:  | d\`    |        | @depre |        | `      |
|        |        | rgb(0, | is     |        | cated` |        |     fi |
|        |        | 0,0);" | used   |        |  tag i |        | eld    |
|        |        | }      | in     |        | s not  |        |     ca |
|        |        |        | KDoc   |        | allowe |        | n      |
|        |        |        |        |        | d      |        |     be |
|        |        |        | **Fix* |        |        |        |     fi |
|        |        |        | *:     |        |     Kd |        | lled   |
|        |        |        | adds   |        | ocForm |        |     to |
|        |        |        | \`@Dep |        | atting |        | o      |
|        |        |        | recate |        | FixTes |        |        |
|        |        |        | d\`    |        | t      |        |        |
|        |        |        | annota |        |        |        |        |
|        |        |        | tion   |        |      ` |        |        |
|        |        |        | with   |        | @depre |        |        |
|        |        |        | messag |        | cated` |        |        |
|        |        |        | e,     |        |  tag s |        |        |
|        |        |        | remove |        | hould  |        |        |
|        |        |        | s      |        | be sub |        |        |
|        |        |        | tag    |        | stitut |        |        |
|        |        |        |        |        | ed wit |        |        |
|        |        |        |        |        | h anno |        |        |
|        |        |        |        |        | tation |        |        |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 2      | 2.4    | [HEADE | **Chec | yes    |     He | \      | -   Ch |
|        |        | R\_WRO | ks**:  |        | aderCo |        | eck    |
|        |        | NG\_FO | warns  |        | mmentR |        |     if |
|        |        | RMAT]{ | if     |        | uleTes |        |     he |
|        |        | style= | there  |        | t      |        | ader   |
|        |        | "color | is no  |        |        |        |     is |
|        |        | : rgb( | newlin |        |        |        |     on |
|        |        | 0,0,0) | e      |        | file h |        |     th |
|        |        | ;"}    | after  |        | eader  |        | e      |
|        |        |        | header |        | commen |        |     ve |
|        |        |        | KDoc   |        | t (pos |        | ry     |
|        |        |        |        |        | itive  |        |     to |
|        |        |        | **Fix* |        | exampl |        | p      |
|        |        |        | *:     |        | e)     |        |     of |
|        |        |        | adds   |        |        |        |     fi |
|        |        |        | newlin |        |        |        | le.    |
|        |        |        | e      |        | header |        |     It |
|        |        |        |        |        |  KDoc  |        | 's     |
|        |        |        |        |        | should |        |     ha |
|        |        |        |        |        |  have  |        | rd     |
|        |        |        |        |        | newlin |        |     to |
|        |        |        |        |        | e afte |        |     de |
|        |        |        |        |        | r it   |        | termin |
|        |        |        |        |        |        |        | e      |
|        |        |        |        |        |     He |        |     wh |
|        |        |        |        |        | aderCo |        | en     |
|        |        |        |        |        | mmentR |        |     it |
|        |        |        |        |        | uleFix |        | 's     |
|        |        |        |        |        | Test   |        |     no |
|        |        |        |        |        |        |        | t.     |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        | new li |        |        |
|        |        |        |        |        | ne sho |        |        |
|        |        |        |        |        | uld be |        |        |
|        |        |        |        |        |  inser |        |        |
|        |        |        |        |        | ted af |        |        |
|        |        |        |        |        | ter he |        |        |
|        |        |        |        |        | ader K |        |        |
|        |        |        |        |        | Doc    |        |        |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 2      | 2.4    | [HEADE | **Chec | yes    |     He | mandat | -   Al |
|        |        | R\_MIS | ks**:  |        | aderCo | oryCop | low    |
|        |        | SING\_ | copyri |        | mmentR | yright |     se |
|        |        | OR\_WR | ght    |        | uleTes |        | tting  |
|        |        | ONG\_C | exists |        | t      |        |     co |
|        |        | OPYRIG | on top |        |        |        | pyrigh |
|        |        | HT]{st | of     |        |        |        | t      |
|        |        | yle="c | file   |        | copyri |        |     pa |
|        |        | olor:  | and is |        | ght sh |        | tterns |
|        |        | rgb(0, | proper |        | ould n |        |     vi |
|        |        | 0,0);" | ly     |        | ot be  |        | a      |
|        |        | }      | format |        | placed |        |     co |
|        |        |        | ted    |        |  insid |        | nfigur |
|        |        |        | (as a  |        | e KDoc |        | ation  |
|        |        |        | block  |        |        |        |        |
|        |        |        | commen |        |        |        |        |
|        |        |        | t)     |        | copyri |        |        |
|        |        |        |        |        | ght sh |        |        |
|        |        |        | **Fix* |        | ould n |        |        |
|        |        |        | *:     |        | ot be  |        |        |
|        |        |        | adds   |        | placed |        |        |
|        |        |        | copyri |        |  insid |        |        |
|        |        |        | ght    |        | e sing |        |        |
|        |        |        | if it  |        | le lin |        |        |
|        |        |        | is     |        | e comm |        |        |
|        |        |        | missin |        | ent    |        |        |
|        |        |        | g      |        |        |        |        |
|        |        |        | and    |        |     He |        |        |
|        |        |        | requir |        | aderCo |        |        |
|        |        |        | ed     |        | mmentR |        |        |
|        |        |        |        |        | uleFix |        |        |
|        |        |        |        |        | Test   |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        | if no  |        |        |
|        |        |        |        |        | copyri |        |        |
|        |        |        |        |        | ght is |        |        |
|        |        |        |        |        |  prese |        |        |
|        |        |        |        |        | nt and |        |        |
|        |        |        |        |        |  manda |        |        |
|        |        |        |        |        | toryCo |        |        |
|        |        |        |        |        | pyrigh |        |        |
|        |        |        |        |        | t=true |        |        |
|        |        |        |        |        | , it i |        |        |
|        |        |        |        |        | s adde |        |        |
|        |        |        |        |        | d      |        |        |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 2      | 2.4    | HEADER | **Chec |     no |     He | \      | -   De |
|        |        | \_CONT | ks**:  |        | aderCo |        | tect   |
|        |        | AINS\_ | header |        | mmentR |        |     au |
|        |        | DATE\_ | KDoc   |        | uleTes |        | thor   |
|        |        | OR\_AU | contai |        | t      |        |     by |
|        |        | THOR   | ns     |        |        |        |     ot |
|        |        |        | \`@aut |        |        |        | her    |
|        |        |        | hor\`  |        | `@auth |        |     pa |
|        |        |        | tag    |        | or tag |        | tterns |
|        |        |        |        |        |  is no |        |     (e |
|        |        |        |        |        | t allo |        | .g.    |
|        |        |        |        |        | wed in |        |     'c |
|        |        |        |        |        |  heade |        | reated |
|        |        |        |        |        | r comm |        |     by |
|        |        |        |        |        | ent`   |        | '      |
|        |        |        |        |        |        |        |     et |
|        |        |        |        |        |        |        | c.)    |
|        |        |        |        |        |        |        | -   De |
|        |        |        |        |        |        |        | tect   |
|        |        |        |        |        |        |        |     cr |
|        |        |        |        |        |        |        | eation |
|        |        |        |        |        |        |        |     da |
|        |        |        |        |        |        |        | te     |
|        |        |        |        |        |        |        |     (n |
|        |        |        |        |        |        |        | o      |
|        |        |        |        |        |        |        |     st |
|        |        |        |        |        |        |        | andard |
|        |        |        |        |        |        |        |     ta |
|        |        |        |        |        |        |        | g      |
|        |        |        |        |        |        |        |     ev |
|        |        |        |        |        |        |        | en     |
|        |        |        |        |        |        |        |     in |
|        |        |        |        |        |        |        |     ja |
|        |        |        |        |        |        |        | vadoc) |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 2      | 2.4    | [HEADE | **Chec | no     |     He | \      | \      |
|        |        | R\_MIS | k:**   |        | aderCo |        |        |
|        |        | SING\_ | warns  |        | mmentR |        |        |
|        |        | IN\_NO | if     |        | uleTes |        |        |
|        |        | N\_SIN | file   |        | t      |        |        |
|        |        | GLE\_C | with   |        |        |        |        |
|        |        | LASS\_ | zero   |        |        |        |        |
|        |        | FILE]{ | or     |        | file w |        |        |
|        |        | style= | &gt;1  |        | ith ze |        |        |
|        |        | "color | classe |        | ro cla |        |        |
|        |        | : rgb( | s      |        | sses s |        |        |
|        |        | 0,0,0) | doesn' |        | hould  |        |        |
|        |        | ;"}    | t      |        | have h |        |        |
|        |        |        | have   |        | eader  |        |        |
|        |        |        | header |        | KDoc   |        |        |
|        |        |        | KDoc   |        |        |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        | file w |        |        |
|        |        |        |        |        | ith mu |        |        |
|        |        |        |        |        | ltiple |        |        |
|        |        |        |        |        |  class |        |        |
|        |        |        |        |        | es sho |        |        |
|        |        |        |        |        | uld ha |        |        |
|        |        |        |        |        | ve hea |        |        |
|        |        |        |        |        | der KD |        |        |
|        |        |        |        |        | oc     |        |        |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 2      | 2.4    | HEADER | **Chec | yes    |     He | \      | \      |
|        |        | \_NOT\ | k**:   |        | aderCo |        |        |
|        |        | _BEFOR | warns  |        | mmentR |        |        |
|        |        | E\_PAC | if     |        | uleTes |        |        |
|        |        | KAGE   | header |        | t      |        |        |
|        |        |        | KDoc   |        |        |        |        |
|        |        |        | if     |        | header |        |        |
|        |        |        | file   |        | KDoc   |        |        |
|        |        |        | is     |        | should |        |        |
|        |        |        | locate |        | be     |        |        |
|        |        |        | d      |        | placed |        |        |
|        |        |        | not    |        | before |        |        |
|        |        |        | before |        | packag |        |        |
|        |        |        | packag |        | e      |        |        |
|        |        |        | e      |        | and    |        |        |
|        |        |        | direct |        | import |        |        |
|        |        |        | ive    |        | s      |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        | **Fix: |        |        |        |        |
|        |        |        | **     |        |        |        |        |
|        |        |        | moves  |        |        |        |        |
|        |        |        | this   |        |        |        |        |
|        |        |        | KDoc   |        |        |        |        |
+--------+--------+--------+--------+--------+--------+--------+--------+
| 2      | 2.7    | COMMEN | **Chec |     no |     Co | \      | -   Of |
|        |        | TED\_O | k**:   |        | mmente |        | fset   |
|        |        | UT\_CO | warns  |        | dCodeT |        |     is |
|        |        | DE     | if     |        | est    |        |     lo |
|        |        |        | commen |        |        |        | st     |
|        |        |        | ted    |        |        |        |     wh |
|        |        |        | code   |        | Should |        | en     |
|        |        |        | is     |        |  warn  |        |     jo |
|        |        |        | detect |        | if com |        | ined   |
|        |        |        | ed     |        | mented |        |     EO |
|        |        |        | (when  |        |  out i |        | L      |
|        |        |        | un-com |        | mport  |        |     co |
|        |        |        | mented |        | or pac |        | mments |
|        |        |        | ,      |        | kage d |        |     ar |
|        |        |        | can be |        | irecti |        | e      |
|        |        |        | parsed |        | ve is  |        |     sp |
|        |        |        | )      |        | detect |        | lit    |
|        |        |        |        |        | ed (si |        |     ag |
|        |        |        |        |        | ngle l |        | ain    |
|        |        |        |        |        | ine co |        |        |
|        |        |        |        |        | mments |        |        |
|        |        |        |        |        | )      |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        | Should |        |        |
|        |        |        |        |        |  warn  |        |        |
|        |        |        |        |        | if com |        |        |
|        |        |        |        |        | mented |        |        |
|        |        |        |        |        |  out i |        |        |
|        |        |        |        |        | mports |        |        |
|        |        |        |        |        |  are d |        |        |
|        |        |        |        |        | etecte |        |        |
|        |        |        |        |        | d (blo |        |        |
|        |        |        |        |        | ck com |        |        |
|        |        |        |        |        | ments) |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        | Should |        |        |
|        |        |        |        |        |  warn  |        |        |
|        |        |        |        |        | if com |        |        |
|        |        |        |        |        | mented |        |        |
|        |        |        |        |        |  out c |        |        |
|        |        |        |        |        | ode is |        |        |
|        |        |        |        |        |  detec |        |        |
|        |        |        |        |        | ted (b |        |        |
|        |        |        |        |        | lock c |        |        |
|        |        |        |        |        | omment |        |        |
|        |        |        |        |        | s)     |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        | Should |        |        |
|        |        |        |        |        |  warn  |        |        |
|        |        |        |        |        | if com |        |        |
|        |        |        |        |        | mented |        |        |
|        |        |        |        |        |  out c |        |        |
|        |        |        |        |        | ode is |        |        |
|        |        |        |        |        |  detec |        |        |
|        |        |        |        |        | ted (s |        |        |
|        |        |        |        |        | ingle  |        |        |
|        |        |        |        |        | line c |        |        |
|        |        |        |        |        | omment |        |        |
|        |        |        |        |        | s)     |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        | Should |        |        |
|        |        |        |        |        |  warn  |        |        |
|        |        |        |        |        | if com |        |        |
|        |        |        |        |        | mented |        |        |
|        |        |        |        |        |  out f |        |        |
|        |        |        |        |        | unctio |        |        |
|        |        |        |        |        | n is d |        |        |
|        |        |        |        |        | etecte |        |        |
|        |        |        |        |        | d (sin |        |        |
|        |        |        |        |        | gle li |        |        |
|        |        |        |        |        | ne com |        |        |
|        |        |        |        |        | ments) |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        | Should |        |        |
|        |        |        |        |        |  warn  |        |        |
|        |        |        |        |        | if com |        |        |
|        |        |        |        |        | mented |        |        |
|        |        |        |        |        |  out f |        |        |
|        |        |        |        |        | unctio |        |        |
|        |        |        |        |        | n is d |        |        |
|        |        |        |        |        | etecte |        |        |
|        |        |        |        |        | d (sin |        |        |
|        |        |        |        |        | gle li |        |        |
|        |        |        |        |        | ne com |        |        |
|        |        |        |        |        | ments  |        |        |
|        |        |        |        |        | with s |        |        |
|        |        |        |        |        | urroun |        |        |
|        |        |        |        |        | ding t |        |        |
|        |        |        |        |        | ext)   |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        | Should |        |        |
|        |        |        |        |        |  warn  |        |        |
|        |        |        |        |        | if com |        |        |
|        |        |        |        |        | mented |        |        |
|        |        |        |        |        |  out f |        |        |
|        |        |        |        |        | unctio |        |        |
|        |        |        |        |        | n is d |        |        |
|        |        |        |        |        | etecte |        |        |
|        |        |        |        |        | d (blo |        |        |
|        |        |        |        |        | ck com |        |        |
|        |        |        |        |        | ment)  |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        | Should |        |        |
|        |        |        |        |        |  warn  |        |        |
|        |        |        |        |        | if det |        |        |
|        |        |        |        |        | ects c |        |        |
|        |        |        |        |        | omment |        |        |
|        |        |        |        |        | ed out |        |        |
|        |        |        |        |        |  code  |        |        |
|        |        |        |        |        | (examp |        |        |
|        |        |        |        |        | le wit |        |        |
|        |        |        |        |        | h inde |        |        |
|        |        |        |        |        | nts)   |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        |        |        |        |
|        |        |        |        |        | Should |        |        |
|        |        |        |        |        |  warn  |        |        |
|        |        |        |        |        | if det |        |        |
|        |        |        |        |        | ects c |        |        |
|        |        |        |        |        | omment |        |        |
|        |        |        |        |        | ed out |        |        |
|        |        |        |        |        |  code  |        |        |
|        |        |        |        |        | (examp |        |        |
|        |        |        |        |        | le wit |        |        |
|        |        |        |        |        | h IDEA |        |        |
|        |        |        |        |        |  style |        |        |
|        |        |        |        |        |  inden |        |        |
|        |        |        |        |        | ts)    |        |        |
+--------+--------+--------+--------+--------+--------+--------+--------+
