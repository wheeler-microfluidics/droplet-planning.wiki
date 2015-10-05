Welcome to the droplet-planning wiki!

# TODO #

 - Highlight/draw list of edges in `graph` on device.
     * `draw_connections(axis, centers, graph, connection_ids)`
     * `connection_ids`: A list of index numbers in table of connections
       (where columns are `source`, `destination`, `cost`).
 - Path routing API
     * `connection_ids = find_path(graph, i, j)`
         - Return list of edge indexes (in `graph` for "short-ish" path between nodes `i` and `j`.

# Suggestions #
* For part 1, I suggest we call it `highlight_connections` because `draw_connections` will draw the basic paths (which you have already implemented) while `highlight_connections` will **highlight** the path we want to traverse
