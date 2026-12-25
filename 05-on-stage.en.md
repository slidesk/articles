# On stage with SliDesk: speaker view, timers and a connected audience

*SliDesk series, part 5 of 6. Previous: [Git and CI](04-git-and-ci.en.md). Next: [migrate and adopt as a team](06-migrate-and-adopt-as-a-team.en.md).*

You judge a slide tool on the day, in front of a room, with five minutes and ten slides to go. Here is what SliDesk offers at that point.

## The speaker view, on your phone

```sh
slidesk my-talk -n
```

The terminal prints the address of the speaker view and a QR code. Scan it with a phone on the same network: you now hold the current slide, the next one, your notes and the timer, and you drive the talk from there.

The link carries a token that gives control of the talk. So do not project this QR code: it is for you alone.

## Timers that warn you

Two annotations go in the slide, outside the notes:

```markdown
## Demo

//@ [] 02:00

//@ < 15:00

/*
Start the terminal before speaking.
*/
```

- `//@ [] 02:00` gives this slide two minutes. After that, the timer turns red.
- `//@ < 15:00` is a checkpoint: if you get there after fifteen minutes, the clock turns red.

With three or four checkpoints, you know halfway through whether you need to speed up, instead of finding out at the end.

## The audience follows on their own screen

While you present, the talk is served live. Anyone who opens its address follows your slides on their own device.

People at the back of the room can zoom in. Links are clickable, and code gets copied rather than photographed. Anyone can go back to a slide they missed, and your next slide change brings them back to you. Nobody but you can move the talk forward.

**In the room**, people only need to be on the same network and open the address shown in the terminal. Some conference Wi-Fi networks stop devices from talking to each other: test beforehand.

**Remotely**, or if the network is not up to it, host the talk on slidesk.link for 72 hours:

```sh
slidesk link login
slidesk link host my-talk
```

The command gives you one address to share with the audience, and two to keep to yourself: the one to present from, and the speaker view.

## A QR code for the room

To share the public address, show it on your first slide:

```sh
slidesk plugin install @gouz/qrcode
```

```markdown
## Follow along

<div class="sd-qrcode" data-url="https://your-public-address" style="width: 300px"></div>
```

## Useful keys

| Key | Effect |
| --- | --- |
| `→`, `Space`, `Page Down` | next slide |
| `←`, `Page Up` | previous slide |
| `b` | black screen, to bring attention back to you |
| `o` | overview, to find a slide again during questions |
| `f` | fullscreen |

## And from a terminal

```sh
slidesk my-talk -t
telnet localhost 2323
```

Your slides as text, in a terminal. Is it essential? No. Does it go down well at a meetup? Yes.

## The checklist before you go on

1. Rehearse once with the Wi-Fi off.
2. Test the speaker view on your phone, on the venue's network.
3. Have a PDF on a USB stick: `slidesk export my-talk`.

Last part: [bring over your existing decks and get your team on board](06-migrate-and-adopt-as-a-team.en.md).
