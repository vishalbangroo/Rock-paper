# Rock-paper
import random

def player(prev_play, opponent_history=[]):
    if prev_play:
        opponent_history.append(prev_play)

    if opponent_history:
        counts = {"R": 0, "P": 0, "S": 0}
        for move in opponent_history:
            counts[move] += 1
        most_common = max(counts, key=counts.get)
        if most_common == "R":
            return "P"
        elif most_common == "P":
            return "S"
        else:
            return "R"

    return random.choice(["R", "P", "S"])
