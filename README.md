# campus-route-finder
Python app that finds the shortest walking route between campus locations using Dijkstra's algorithm.
import heapq


class CampusMap:
    def __init__(self):
        # Graph stored as an adjacency list: place -> [(neighbour, metres)]
        self.graph = {}

    def add_path(self, a, b, metres):
        if metres < 0:
            raise ValueError("Distance cannot be negative")
        self.graph.setdefault(a, []).append((b, metres))
        self.graph.setdefault(b, []).append((a, metres))

    def shortest_route(self, start, end):
        """Dijkstra's algorithm with a priority queue: O((V + E) log E)."""
        if start not in self.graph or end not in self.graph:
            return "Unknown place"

        best = {start: 0}          # shortest distance found so far
        previous = {}              # used to rebuild the route
        queue = [(0, start)]       # (distance, place)

        while queue:
            distance, place = heapq.heappop(queue)
            if distance > best[place]:
                continue           # outdated entry
            if place == end:
                break
            for neighbour, metres in self.graph[place]:
                new_distance = distance + metres
                if new_distance < best.get(neighbour, float("inf")):
                    best[neighbour] = new_distance
                    previous[neighbour] = place
                    heapq.heappush(queue, (new_distance, neighbour))

        if end not in best:
            return "No route found"

        # Walk backwards from the end to the start
        route = [end]
        while route[-1] != start:
            route.append(previous[route[-1]])
        return " -> ".join(reversed(route)) + f" ({best[end]} m)"


def main():
    campus = CampusMap()
    campus.add_path("Gate", "Library", 200)
    campus.add_path("Gate", "Canteen", 100)
    campus.add_path("Canteen", "Library", 50)
    campus.add_path("Library", "Lab", 120)
    campus.add_path("Canteen", "Hostel", 300)
    campus.add_path("Lab", "Hostel", 80)

    print("Places:", ", ".join(campus.graph))
    start = input("From: ").strip()
    end = input("To: ").strip()
    print(campus.shortest_route(start, end))


if __name__ == "__main__":
    main()
