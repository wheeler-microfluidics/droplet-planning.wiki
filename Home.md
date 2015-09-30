Welcome to the droplet-planning wiki!

# TODO #

 - Highlight/draw list of edges in `graph` on device.
     * `draw_connections(axis, centers, graph, connection_ids)`
     * `connection_ids`: A list of index numbers in table of connections
       (where columns are `source`, `destination`, `cost`).
 - Path routing API
     * `connection_ids = find_path(graph, i, j)`
         - Return list of edge indexes (in `graph` for "short-ish" path between nodes `i` and `j`.

test