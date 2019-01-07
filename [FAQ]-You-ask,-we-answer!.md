## How do I set a static IP for my ESP?

Just uncomment `//#define WIFIMGR_SET_MANUAL_IP` in `definitions.h` (20-ish)
and edit the blow below that

```c
#ifdef WIFIMGR_SET_MANUAL_IP
  uint8_t _ip[4] = {192,168,0,128};
  uint8_t _gw[4] = {192,168,0,1};
  uint8_t _sn[4] = {255,255,255,0};
#endif
```

***

## Ask another Question!

Here comes the answer!

```c
Even with a code example!

***
```