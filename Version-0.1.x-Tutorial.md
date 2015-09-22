# Importing Cactus into your project

Importing Cactus into your project is very simple! All you have to do is add the `/CactusReborn/cactus` folder to your `PYTHONPATH`, and then type the following.

    import cactus

Since Cactus comes with a specially-made `__init__.py` file, there's no need to do `cactus.filename.class_or_method`, but rather, you can just type `cactus.class_or_method`. You can however, type out the full names if you want, like this tutorial.

# Locations

Locations are essential to creating a game in Cactus. Locations in essence, describe a place on the "map" the the player of your game will traverse while playing your game. Locations are created using the `cactus.location.Location` class, and have the following parameters.

- `title` - The title of your location.
- `description_enter` - A description to be displayed before the user enters input.
- `description_exit` - A description to be displayed after the user enters *valid* input.
- `is_exit` - Determines whether user input will be obtained and if the game exits or not after "passing" the location.
- `locations` - A dictionary representing possible inputs that map to other location keys. It takes the form of `user_input -> location_key`.

The following is a very simple example location. Do note, it is required that you specify parameter names, or this will not work.

    cactus.location.Location(
        title="The Shire",
        description_enter="As you enter the Shire, you are surrounded by the endless rolling hills.",
        description_exit="As you leave the Shire, you look back and wish that you could stay longer.",
        is_exit=False,
        locations={
            "mordor": "mordor",
            "laketown": "laketown"
        }
    )

# Flowcharts

Flowcharts are how you describe "maps" in Cactus. A flowchart is essentially a dictionary that maps location keys to locations on the map. A flowchart is created using the `cactus.game_flowchart.GameFlowchart` class, and has the following single parameter.

- `locations` - A dictionary representing the "map". It maps location keys to locations on the map in the format `location_key -> location`.

The following is a simple example flowchart. Do note, it is, again, required that you specify the parameter names, or this will not work.

    FLOWCHART = cactus.game_flowchart.GameFlowchart(
        locations={
            "start": cactus.location.Location(
                title="The Shire",
                description_enter="As you enter the Shire, you are surrounded by the endless rolling hills.",
                description_exit="As you leave the Shire, you look back and wish that you could stay longer.",
                is_exit=False,
                locations={
                    "mordor": "mordor",
                    "laketown": "laketown"
                }
            ),
            "mordor": cactus.location.Location(
                title="Mordor",
                description_enter="As you enter Mordor, the Dark Lord Sauron spots you and kills you.",
                description_exit="As you pass out of Arda, you reflect on your bad decision.",
                is_exit=True,
                locations={}
            ),
            "laketown": cactus.location.Location(
                title="Laketown",
                description_enter="As soon as you enter Laketown, you realize that there is no Laketown.",
                description_exit="You leave Laketown, disappointed.",
                is_exit=True,
                locations={}
            )
        }
    )

# Running the game

Finally, once you've created a flowchart, and filled it with locations, the last thing you need to do is call the function `cactus.main_game.play_game`. This function has the following parameters.

- `title` - The title of your game.
- `description` - The description for your game.
- `prompt` - The input prompt for your game.
- `flowchart` - The created flowchart for your game.
- `case_sensitive` - Whether or not user input is lowered.
- `error_message` - The error message to be displayed when the user enters invalid input.
- `global_commands` - A dictionary of commands that reference functions. If the user enters any of these anywhere during the game, the corresponding function will be executed. *(Currently not implemented.)*

The following is a sample call. Do note, it is, again, required that you specify the parameter names, or this will not work.

    cactus.main_game.play_game(
        name="LOTR Quest",
        description="Some dumb LOTR quest.",
        prompt="> ",
        flowchart=FLOWCHART,
        case_sensitive=False,
        error_message="Enter the correct input!",
        global_commands={
            "!exit": sys.exit
        }
    )

---

*A full sample "game" can be found at [`/CactusReborn/vs_start.py`](https://github.com/ShearOfDoom/CactusReborn/blob/master/CactusReborn/vs_start.py).*