# Final exam

Exam ID: MHS-F26-D3W7F9R6

## 08 Web traffic
08.Command: cat evidence/http.txt

08. Output:
    GET /portal HTTP/1.1
    Host: portal.example.invalid
    
    HTTP/1.1 200 OK
    Content-Type: text/html
    
    POST /login HTTP/1.1
    Host: portal.example.invalid
    
    HTTP/1.1 302 Found
    Location: /portal/d3w7f9r6
    Set-Cookie: MHS_D3W7=03b197d9364d3f1c5ef27002; Secure; SameSite=Lax

## 09 SQL evidence
09.Command: cat evidence/access.log

09.Output:
    453282 192.0.2.223 GET /appointments?last_name=%27%20OR%20%271%27%3D%271 HTTP/1.1
    355996 192.0.2.115 GET /appointments?last_name=%27%20UNION%20SELECT%20NULL%2C1203%2CNULL%20-- HTTP/1.1
    190402 192.0.2.70 GET /appointments?last_name=Smith HTTP/1.1
    412099 192.0.2.77 GET /appointments?last_name=Jones%27%20-- HTTP/1.1
    Cahroni-academy@webshell:~/saved_files$ ^C
    Cahroni-academy@webshell:~/saved_files$ python3 -c "import urllib.parse; print(urllib.parse.unquote(open('evidence/access.log').read()))" > decoded.log

09.Command: python3 -c "import urllib.parse; print(urllib.parse.unquote(open('evidence/access.log').read()))" > decoded.log
09.Command: cat decoded.log

09.Output:
    453282 192.0.2.223 GET /appointments?last_name=' OR '1'='1 HTTP/1.1
    355996 192.0.2.115 GET /appointments?last_name=' UNION SELECT NULL,1203,NULL -- HTTP/1.1
    190402 192.0.2.70 GET /appointments?last_name=Smith HTTP/1.1
    412099 192.0.2.77 GET /appointments?last_name=Jones' -- HTTP/1.1

## 10 Binary inspection
10.Command:  strings evidence/monitor.elf

10.Output:
/lib64/ld-linux-x86-64.so.2
__libc_start_main
libc.so.6
GLIBC_2.34
__gmon_start__
PTE1
MHS-BIN-da94408057631b72
GCC: (Debian 14.2.0-19) 14.2.0
crt1.o
__abi_tag
crtstuff.c
deregister_tm_clones
__do_global_dtors_aux
completed.0
__do_global_dtors_aux_fini_array_entry
frame_dummy
__frame_dummy_init_array_entry
sample.c
__FRAME_END__
_DYNAMIC
__GNU_EH_FRAME_HDR
_GLOBAL_OFFSET_TABLE_
__libc_start_main@GLIBC_2.34
_edata
_fini
__data_start
__gmon_start__
__dso_handle
_IO_stdin_used
_end
_dl_relocate_static_pie
__bss_start
main
evidence
__TMC_END__
_init
.symtab
.strtab
.shstrtab
.note.gnu.property
.note.gnu.build-id
.interp
.gnu.hash
.dynsym
.dynstr
.gnu.version
.gnu.version_r
.rela.dyn
.init
.text
.fini
.rodata
.eh_frame_hdr
.eh_frame
.note.ABI-tag
.init_array
.fini_array
.dynamic
.got
.got.plt
.data
.bss
.comment

10.Command: xxd evidence/monitor.elf | head

10. Output: 
    00000000: 7f45 4c46 0201 0100 0000 0000 0000 0000  .ELF............
    00000010: 0200 3e00 0100 0000 2010 4000 0000 0000  ..>..... .@.....
    00000020: 4000 0000 0000 0000 0836 0000 0000 0000  @........6......
    00000030: 0000 0000 4000 3800 0e00 4000 1c00 1b00  ....@.8...@.....
    00000040: 0600 0000 0400 0000 4000 0000 0000 0000  ........@.......
    00000050: 4000 4000 0000 0000 4000 4000 0000 0000  @.@.....@.@.....
    00000060: 1003 0000 0000 0000 1003 0000 0000 0000  ................
    00000070: 0800 0000 0000 0000 0300 0000 0400 0000  ................
    00000080: 9403 0000 0000 0000 9403 4000 0000 0000  ..........@.....
    00000090: 9403 4000 0000 0000 1c00 0000 0000 0000  ..@.............

10.Command: sha256sum evidence/monitor.elf 

10:Output: 
    590162962fe6d7d64332f3bf227771d8bdee5d0cc4bcd5b048964fb44f57a5ae  evidence/monitor.elf

10.Command: readelf -h evidence/monitor.elf

10.Output:
    File: evidence/monitor.elf
    ELF Header:
      Magic:   7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00 
      Class:                             ELF64
      Data:                              2's complement, little endian
      Version:                           1 (current)
      OS/ABI:                            UNIX - System V
      ABI Version:                       0
      Type:                              EXEC (Executable file)
      Machine:                           Advanced Micro Devices X86-64
      Version:                           0x1
      Entry point address:               0x401020
      Start of program headers:          64 (bytes into file)
      Start of section headers:          13832 (bytes into file)
      Flags:                             0x0
      Size of this header:               64 (bytes)
      Size of program headers:           56 (bytes)
      Number of program headers:         14
      Size of section headers:           64 (bytes)
      Number of section headers:         28
      Section header string table index: 27

## 11 Memory evidence
11.Command: cat evidence/memory-layout.txt && python3 -c 'data = bytes.fromhex("".join(open("evidence/memory.hex").read().split())); print("Len:", len(data), "\nHead:", data[:64])'

11.Output:
    Buffer starts at offset 0, capacity 64 bytes. Four saved frame bytes follow buffer. Next four bytes are saved return address, little endian. Remaining bytes are captured evidence. Do not execute bytes.
    Len: 80 
    Head: b'\x90\x90\x90\x90\x90\x90\x90\x90\x90\x90\x90\x90\x90\x90\x90\x90\x90\x90\x90\x90\x90AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA'

11.Command: python3 -c '
> data = bytes.fromhex("".join(open("evidence/memory.hex").read().split()))
> print("Total len:", len(data))
> print("Frame (64..67):", data[64:68].hex())
> ret_bytes = data[68:72]
> print("Ret raw (68..71):", ret_bytes.hex(), "-> 0x" + ret_bytes[::-1].hex())
> marker_bytes = data[72:80]
> print("Marker raw (72..79):", marker_bytes.hex(), "-> ASCII:", marker_bytes.decode("ascii", errors="replace"))
> '

11.Output:
    Total len: 80
    Frame (64..67): 42424242
    Ret raw (68..71): f878fb18 -> 0x18fb78f8
    Marker raw (72..79): 6434623436653634 -> ASCII: d4b46e64


## 12 Reverse engineering
12.Command:  strings evidence/pharma.elf | grep -E "https://|/tmp/"

12. Output:
    https://node-d3w7f9r6.example.invalid/update
    /tmp/.d3w7f9r6.pid

12.Command: strings evidence/pharma.elf | grep "ENC:" | sed 's/.*ENC://' | base64 -d; echo

12.Output: MHS-REV-c7c511924efa7762

12.Command:sha256sum evidence/pharma.elf | cut -c 1-8

12.Output: d7f774f4

## 13 Ledger evidence
13.Command: cat -A evidence/ledger-tip.txt

13.Output: 900400$

13.Command: head -n 15 evidence/wallet_history.csv | column -t -s,

13.Output: 
    id      type      amount_sats  height  receipt_ref  fee_sats
    RD3W71  receipt   63326        900390               0
    RD3W72  receipt   63377        900391               0
    RD3W73  receipt   23833        900392               0
    TD3W71  transfer  63107        900395  RD3W71       219
    TD3W72  transfer  63177        900396  RD3W72       200


