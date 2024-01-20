Making your keyboard a live heatmap of the keys you type:
```py
import keyboard
from time import sleep
from colour import Color

from darkchromasdk.chroma_sdk import ChromaSDK

key_usage = {}

yellow = Color("yellow")
red = Color("red")

yellow_rgb = (255, 255, 0)
orange_rgb = (255, 165, 0)
red_rgb = (255, 0, 0)

background_color = (87, 87, 87)

colors = {
    "yellow": yellow_rgb,
    "orange": orange_rgb,
    "red": red_rgb
}

color_resolution = 200
color_gradient = list(yellow.range_to(red, color_resolution))


# Callback function for keyboard events
def on_key_event(event):
    global key_usage

    if event.event_type == keyboard.KEY_DOWN:
        if event.is_keypad:
            event.name = "keypad " + event.name
        key = event.name.replace(" ", "_").lower()

        if key not in key_usage:
            key_usage[key] = 1
        else:
            # Sort the values in descending order
            sorted_values = sorted(key_usage.values(), reverse=True)
            current_index = sorted_values.index(key_usage[key])

            # if the current key value is 10 greater than the value below it do nothing
            if key_usage[key] - sorted_values[current_index + 1] <= 10:
                key_usage[key] += 1

        sleep(.1)


def main():
    global key_usage

    chroma_sdk = ChromaSDK('O:\\Python Files\\Projects\\heatmap-keyboard-lighting\\config.json')

    chroma_sdk.light_static(background_color)

    keyboard.hook(on_key_event)

    last_grid = None

    while True:
        if key_usage != {}:
            max_key = max(key_usage, key=key_usage.get)

            # make an array with 6 rows and 22 columns of 0
            grid = [[0 for _ in range(22)] for _ in range(6)]

            # set values of the keys
            for key in key_usage:
                if key in chroma_sdk.map:
                    grid[chroma_sdk.map[key][0]][chroma_sdk.map[key][1]] = key_usage[key]

            # scale the values based on max_key
            for row in range(6):
                for column in range(22):
                    grid[row][column] = round((grid[row][column] / key_usage[max_key]) * (color_resolution - 1))

            # set the color of the keys
            for row in range(6):
                for column in range(22):
                    try:
                        if grid[row][column] == 1:
                            grid[row][column] = parse_rgb(yellow_rgb)
                        elif grid[row][column] != 0:
                            grid[row][column] = parse_rgb(tuple(round(x * 255) for x in color_gradient[grid[row][column] - 1].get_rgb()))
                        else:
                            grid[row][column] = parse_rgb(background_color)
                    except IndexError:
                        print(f"error: {grid[row][column] - 1}")

            if grid != last_grid:
                chroma_sdk.send_grid(grid)
                print(f"key usage: {key_usage}")

            last_grid = grid

        sleep(.01)


if __name__ == '__main__':
    main()
```