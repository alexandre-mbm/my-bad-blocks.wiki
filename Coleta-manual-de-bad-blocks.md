# Comando

```bash
$ dmesg | grep -i -E '([Ii]\/[Oo] error)' | sed 's/^\[[\.0-9 ]*\] //g' | uniq -c
```

# Registros

## 1 ‒

     28 end_request: I/O error, dev sda, sector 70947100
     98 end_request: I/O error, dev sda, sector 70947104

## 2 ‒ Qua Ago  6 23:51:57 BRT 2014

     27 end_request: I/O error, dev sda, sector 70947104

## 3 ‒ Qui Ago 14 02:52:56 BRT 2014

    125 end_request: I/O error, dev sda, sector 70947104
      2 end_request: I/O error, dev sda, sector 78560247
      1 end_request: I/O error, dev sda, sector 78560248
      1 end_request: I/O error, dev sda, sector 78560256
      1 end_request: I/O error, dev sda, sector 78560265
      1 end_request: I/O error, dev sda, sector 78560278
     34 end_request: I/O error, dev sda, sector 70947104

## 4 ‒ Sex Ago 15 04:22:33 BRT 2014

     45 end_request: I/O error, dev sda, sector 70947104
      1 end_request: I/O error, dev sda, sector 79988696
      2 end_request: I/O error, dev sda, sector 70947104

## 5 ‒ Sex Ago 15 13:41:45 BRT 2014

      1 end_request: I/O error, dev sda, sector 79988696
      3 end_request: I/O error, dev sda, sector 70947104

## 6 ‒ Dom Ago 17 00:43:20 BRT 2014

     48 end_request: I/O error, dev sda, sector 70947104
     13 Buffer I/O error on device sdc, logical block 0
      1 Buffer I/O error on device sdc, logical block 1
      1 Buffer I/O error on device sdc, logical block 2
      1 Buffer I/O error on device sdc, logical block 3
      1 Buffer I/O error on device sdc, logical block 0
      2 Buffer I/O error on device sdc, logical block 536870911
      1 Buffer I/O error on device sdc, logical block 0
     12 end_request: I/O error, dev sda, sector 70947104

Talvez tenha sido o acesso a um slot vazio de cartão micro SD.

## 7 ‒ Qua Set  3 12:14:08 BRT 2014

     16 end_request: I/O error, dev sda, sector 70947104
      2 end_request: I/O error, dev sda, sector 79642136
    133 end_request: I/O error, dev sda, sector 70947104

# Maio de 2015

```console
$ dmesg | grep -i -A 3 -E "I.O error"
[  497.358207] end_request: I/O error, dev sda, sector 71007275
[  497.359102] btrfs: bdev /dev/sda2 errs: wr 0, rd 3616, flush 0, corrupt 0, gen 0
[  497.360018] ata2: EH complete
[  497.360040] incomplete page read in btrfs with offset 1536 and length 2560
--
[  499.590235] end_request: I/O error, dev sda, sector 71007275
[  499.591315] btrfs: bdev /dev/sda2 errs: wr 0, rd 3617, flush 0, corrupt 0, gen 0
[  499.592414] ata2: EH complete
[  499.592419] incomplete page read in btrfs with offset 1536 and length 2560
--
[  501.850255] end_request: I/O error, dev sda, sector 71007275
[  501.851529] btrfs: bdev /dev/sda2 errs: wr 0, rd 3618, flush 0, corrupt 0, gen 0
[  501.852842] ata2: EH complete
[  501.852846] incomplete page read in btrfs with offset 1536 and length 2560
```