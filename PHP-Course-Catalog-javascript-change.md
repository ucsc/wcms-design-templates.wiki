Affected file: /home/wcmsuser/dev/phpapps/course-info/classes/view/CourseCatalogView.php
Line number: 130

The following javascript in the course catalog PHP page caused course titles to disappear on page load:

```` javascript
$("span[id^='crse_id']").toggle(
  function() {
    $(this).parent().parent().next().children().first().show(200)
  },
  function() {
    $(this).parent().parent().next().children().first().hide(200)
  }
);
````

This code was intended to toggle course descriptions when a user clicked the title. However, it was not bound to a click event. This meant that the `toggle()` function was fired on page load, meaning the titles disappeared.

Tom showed me how to edit the PHP files in the phpapps directory on the dev server, so I have replaced the code above (commented it out), with the following code:

```` javascript
$( "span[id^='crse_id']" ).click(function() {
  $(this).parent().parent().next().children().first().toggle( "slow" );
});
````

This binds the intended behavior (toggle course descriptions when titles are clicked) to a `click` event, rather than firing the `toggle` event on page load.

