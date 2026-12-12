## Set the number of columns

The number of columns depends on the width of the container, up to four columns. When the container is resized, the grid adds or removes columns to match.

Set `maxColumns` to limit the number of columns, from 1 to 4. A narrow container can still show fewer columns than `maxColumns`. Without `maxColumns`, the grid never shows more columns than cards, so a few cards fill the whole row. Only direct `SelectionCard` children are counted, so if your cards are rendered by another component, set `maxColumns`, because the wrapper component counts as one card.

Place `SelectionCards` in a container that defines its width. Inside a flex row or a container sized to its content, the grid collapses to the width of its content.
