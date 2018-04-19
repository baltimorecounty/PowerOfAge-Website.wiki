Each year we need to update the [North](http://www.powerofageexpo.com/floor-plan/north-hall.html) and [South Hall](http://www.powerofageexpo.com/floor-plan/south-hall.html) floor plans with a new list of exhibitors. This document describes how to successfully update the floor plan so that it is represented on the site.

## Exhibitor Data
1. Create a new Content Collection with the type of 'Power_of_Age_Booth Assignments'
1. Name the content collection `{year}-exhibitors.html` where {year} is the desired year for the expo
1. Add the content for the desired years booth assignments

_Note_: Be sure to "TODO, looking for the word archive here, but i dont think thats what is happening" the previous years data

## Updating the Page to See the New Results
In order to see the updated results, you will need to make a small change to the [North](http://www.powerofageexpo.com/floor-plan/north-hall.html) and [South Hall](http://www.powerofageexpo.com/floor-plan/south-hall.html) floor plan pages.

1. Navigate to the page in Site Executive
1. Edit the Properties of that page
1. In the head section you will see some code that looks like this:

    ```html
    <script>
    $(document).ready(function() {
    seniorExpo.pageSpecific.seniorExpoBooths.init('2018');
    });
    </script>
    ```
    You will **ONLY** need to change the '2018' to the desired year.
1. Save the properties
1. Publish the Page

If you do not see the results you are expecting bug your favorite JavaScript developer at Baltimore County.
