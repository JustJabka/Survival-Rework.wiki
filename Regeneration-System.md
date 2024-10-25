# Harder regeneration system
- Regeneration by saturation is disabled (gamerule naturalRegeneration false)
- To regenerate HP![heart](https://cdn.modrinth.com/data/cached_images/2834dee99f3e6a0bbce79d8b5e094f88e3efd0a8.png), the player must craft a medicinal powder, then soak it in water to get a medicinal ointment

![Medicinal Powder](https://cdn.modrinth.com/data/cached_images/96559cbd43eecef0cf5d07202165406d0127581c.png)

![Medicinal Ointment craft](https://cdn.modrinth.com/data/q6nVRk2f/images/a764596fee6f245c44016e3b14c00d13842d702e.gif)



# Bleeding
If player has less than 70% HP![heart](https://cdn.modrinth.com/data/cached_images/2834dee99f3e6a0bbce79d8b5e094f88e3efd0a8.png) and takes damage, a bleeding effect with N chances is triggered.

**N - depends on chestplate that the player is wearing**
1. No chestplate/elytra![empy](https://cdn.modrinth.com/data/cached_images/88b57f201909ff7d5cd86db4c482a651cef4d292.png)![elytra](https://cdn.modrinth.com/data/cached_images/ee7677cbe39380242f45f45c67b01ab1e748389a.png) - 100%
1. Leather Tunic![leather_chestplate](https://cdn.modrinth.com/data/cached_images/3b768781235a5057ae3031c80db339e55fd2a992.png) - 85%
1. Golden Chestplate![golden_chestplate](https://cdn.modrinth.com/data/cached_images/5ee86a48147c7b67a6563c33fb79618d4ba5704a.png) - 75%
1. Chainmail Chestplate![chainmail_chestplate](https://cdn.modrinth.com/data/cached_images/266abc931c89315004e560e305656e8722311eb6.png) - 65%
1. Iron Chestplate![iron_chestplate](https://cdn.modrinth.com/data/cached_images/6a373bb621c883bdd22f984b9d8c03ff3169e2fd.png) - 45%
1. Diamond Chestplate![diamond_chestplate](https://cdn.modrinth.com/data/cached_images/90ddfed617b270ca80a650f728d3eff76f6772c1.png) - 35%
1. Netherite Chestplate![netherite_chestplate](https://cdn.modrinth.com/data/cached_images/e86d23a0cc2ffc135be2c215e60fe314f36fc3f3.png) - 25%

![bleeding](https://cdn.modrinth.com/data/q6nVRk2f/images/3553cae581f9d82cd03fbedc5fe4304a40a1a96a.gif)

Every 7 seconds, players with bleeding take N damage.

**N - depends on the amount of HP the player has**
1. 70%-100% HP![heart](https://cdn.modrinth.com/data/cached_images/2834dee99f3e6a0bbce79d8b5e094f88e3efd0a8.png) - 1 Damage (![half heart](https://cdn.modrinth.com/data/cached_images/f606714853e6d1216173e5d932fd02cb5bd41040.png))
1. 50%-69% HP![heart](https://cdn.modrinth.com/data/cached_images/2834dee99f3e6a0bbce79d8b5e094f88e3efd0a8.png) - 2 Damage (![heart](https://cdn.modrinth.com/data/cached_images/2834dee99f3e6a0bbce79d8b5e094f88e3efd0a8.png))
1. 30%-49% HP![heart](https://cdn.modrinth.com/data/cached_images/2834dee99f3e6a0bbce79d8b5e094f88e3efd0a8.png) - 3 Damage (![heart](https://cdn.modrinth.com/data/cached_images/2834dee99f3e6a0bbce79d8b5e094f88e3efd0a8.png)![half heart](https://cdn.modrinth.com/data/cached_images/f606714853e6d1216173e5d932fd02cb5bd41040.png))
1. 1%-29% Hp![heart](https://cdn.modrinth.com/data/cached_images/2834dee99f3e6a0bbce79d8b5e094f88e3efd0a8.png) - 4 Damage (![heart](https://cdn.modrinth.com/data/cached_images/2834dee99f3e6a0bbce79d8b5e094f88e3efd0a8.png)![heart](https://cdn.modrinth.com/data/cached_images/2834dee99f3e6a0bbce79d8b5e094f88e3efd0a8.png))

Players with bleeding effect cannot get regeneration.

To remove bleeding effect, you need to craft a bandage, which can be crafted from any wool and three strings, and use it.

![bandage](https://cdn.modrinth.com/data/cached_images/d51031e79aa2df858f7e793e84356f92661b402b.png)