return values of env.step():
 ob, reward, done, health = env.step(x)
- ob: [224][300][3] RGB of each pixel
- reward: not working well, do not use
- done: True if someone collects 2 wins
- health: dictionary[rounds_won, wins, enemy_health, health, enemy_rounds_won]