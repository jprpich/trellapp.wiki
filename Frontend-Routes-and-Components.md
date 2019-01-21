## Main Components 

* `Root`
  * `App`
    * `NavBar`
    * `Main`


## Routes 

* `/`
  * `Home`

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/boards`
  * `BoardIndex`
  * `BoardForm`

* `/boards/:id`
  * `ListIndex`
    * `ListItem`
      * `CardIndex`
        * `CardItem`
      * `CardForm`
  * `ListForm`

* `/cards/:id`
  * `CardShow`
    * `CommentIndex`
      * `CommentItem`
    * `CommentForm`