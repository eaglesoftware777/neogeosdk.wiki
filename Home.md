Welcome to the neogeosdk wiki!


| Function                                                              | Description                                             | 
| ----------------------------------------------------------------------|:-------------------------------------------------------:| 
| void      vram_SCB1(uint16_t *,uint16_t *,uint8_t)                    | set SCB1 sprite param (set sprite tiles,palette,flags)  | 
| uint16_t  setSCB2(uint16_t,uint16_t)                                  | set SCB2 sprite param (set sprite shrink values H/V)    |
| uint16_t  setSCB3(uint16_t,uint16_t,uint16_t)                         | set SCB3 sprite param (set sprite Y positions,flags)    |  
| uint16_t  setSCB4(uint16_t)                                           | set SCB4 sprite param (set sprite X positions)          |
| void  setBACKDROP(uint16_t)                                           | set current backdrop color                              |
| void load_palettes(uint16_t*, uint16_t*)                              | load palette to palettes offset                         |
| void vram_init(uint16_t,uint16_t)                                     | init VRAM                                               |
| void setpal(uint16_t *,uint16_t ...)                                  | define palette                                          |
| void vram_sfix(uint16_t,uint16_t,uint16_t)                            | load sfix                                               |
| void vram_sprite (uint16_t ,uint16_t  ,uint16_t ,uint16_t*, ...)      | load sprite on vram                                     |
| void vram_sprite_mvx(uint16_t,uint16_t)                               | sprite move X                                           |
| void vram_sprite_mvy(uint16_t,uint16_t)                               | sprite move Y                                           |
| void mess_outtest(void)                                               | NeoGeo manual messout function example test             |
| void fixtext_out(uint16_t, uint16_t,char *,short)                     | text out on fix area                                    |
| void setBIOSMESSBusy(void)                                            | set BIOSMESS flag busy                                  |
| void setBIOSMESSReady(void)                                           | set BIOSMESS flag ready                                 |
| void clearFix(void)                                                   | clear fix data from screen area                         |
| void clearSprs(void)                                                  | clear sprites from screen  area                         |
| void cyclexms(int)                                                    | cycle for n ms                                          |
| void waitVbl(void)                                                    | wait for VBL event                                      |
| void playSoundtest(uint16_t)                                          | play sound                                              |
| void fix_svalue1(uint16_t, uint16_t,uint16_t,short,uint16_t)          | write value to fix VRAM                                 |
| void cycle1s(void)                                                    |  ~ 1 second delay                                       |
| int  read_p1credit(void)                                              | read P1 Credits                                         |
| void display_digit(uint16_t, uint16_t,uint32_t,short,uint16_t)        | display a numerical digit on fix area                   |
| void vram_sfix(uint16_t,uint16_t,uint16_t)                            | write to sfix VRAM                                      |
| void playSoundtest(uint16_t)                                          | play sound index via driver command                     |
| void isZ80Ready(void)                                                 | check if Z80 communication is ready                     |
| void sleep1FFF(void)                                                  | loop 0x1FFF                                             |
| void kickWatchDog(void)                                               | kick watchdog                                           |


