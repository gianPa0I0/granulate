# FF_VF_GRANULATE Italiano

Filtro FFMPEG (Granulatore Video) che granula frame precedenti in quello attuale,
Progetto Tesi Triennale IUAV Arti Multimediali  

Release con GUI sviluppato da cranio_is_thinking in release

## Files

- `vf_granulate.c` -> implementazione del filtro

## Integrazione in FFmpeg

Copiare `vf_granulate.c` in `libavfilter/` e aggiungere la voce in
`allfilters.c` "extern const FFFilter ff_vf_granulate;"
e nel `Makefile` "OBJS-$(CONFIG_GRANULATE_FILTER) += vf_granulate.o".
Nella root di ffmpeg, mandare comando "./configure" e poi "make".

## Parametri e utilizzo

`mode` : tipo di grani da usare  
    0 = pixel : grani interi (default)  
    1 = interlaced h : grani a righe alterne  
    2 = interlaced v : grani a colonne alterne  
    3 = dither : grani che alternano pixel originali e granulati in modo casuale  

`zoom` : zoom sul grano (int 1 - 256)

`offset_time` : numero di frame per i quali l'offset sul grano zoomato rimane fisso (int 0 - MAX)

`n_grains` : numero di grani per frame (int 0 - MAX)

`buffer` : numero di frame archiviati nel buffer fifo degli ultimi frame da cui vengono pescati grani (int 1 - 8192)

`grain_w` : larghezza in pixel di ogni grano (int 0 - 8192)

`grain_h` : altezza in pixel di ogni grano  (int 0 - 8192)  

*Se w o h sono a zero, seguiranno le rispettive dimensioni dell'INPUT FILE

`var_size` : larghezza e altezza modificati casualmente, rimanendo nei valori tra 1 e grain_w e grain_h (int 0 - 1)

`ghosting` : divisione dei componenti  
    0 = no ghosting : nessun ghosting (default)  
    1 = luma ghosting : solo componente luma usata per granulare  
    2 = chroma ghosting : solo componente chroma usata per granulare  

`static_grains` : toggle per fissare ogni grano a delle coordinate specifiche (int 0 - 1)

`reset_time` : numero di frame prima del reset delle coordinate fisse (int 0 - MAX)

`delay` : numero di frame per il quale mantenere un delay fisso nel buffer (int 0 default - MAX)

`seed` : seed per AVlfg, quando -1 casuale (-1 - UINT32_MAX - default -1)

## Comandi

Per usare il filtro:  
./ffmpeg -i "path file di input" -vf "granulate=parametro1=x:parametro2=y..." "path di output"  
Per usare il filtro con Output diretto in riproduzione:  
./ffmpeg -stream_loop -1 -re -i "path file di input" -vf "granulate=parameter1=x:parameter2=y..." -f matroska - | (programma di gestione output es. cvlc) -  
I seguenti parametri sono modulabili runtime:  
`mode` `grain_w` `grain_h` `zoom` `offset_time` `ghosting` `static_grains` `reset_time` `delay`  
Per modifica runtime premere `c` sull'interfaccia ffmpeg e scrivere:  
`granulate (time to wait "-1" for ASAP) "param" "value"` Premere invio


# FF_VF_GRANULATE English

FFMPEG Filter (Video Granulator) that granulates past frames in current frame  

A GUI version developed by cranio_is_thinking is available in the release section

## Files

- `vf_granulate.c` -> the filter itself

## FFmpeg compilation

Copy `vf_granulate.c` in `libavfilter/` add record to
`allfilters.c` "extern const FFFilter ff_vf_granulate;"
and to `Makefile` "OBJS-$(CONFIG_GRANULATE_FILTER) += vf_granulate.o".
Go back to ffmpeg root and send command "./configure" and then "make".

## Parameters and usage

`mode` : type of grains  
    0 = pixel : rectangular grains (default)  
    1 = interlaced h : granulates every other line  
    2 = interlaced v : granulates every other column  
    3 = dither : sets random interlacing of granulated pixels and original pixels  

`zoom` : in-grain-zoom (int 1 - 256)

`offset_time` : number of frames before the offset of the zoom is reset (int 0 - MAX)  

`n_grains` : number of grains per frame (int 0 - MAX)  

`buffer` : fifo - number of frames archived (int 1 - 8192)

`grain_w` : width of each grains in pixels (int 0 - 8192)

`grain_h` : height of each grain in pixels (int 0 - 8192)  

*When w or h are set to zero, they will follow the respective size of the INPUT FILE

`var_size` : toggle random grain size, uses width and height as max value (int 0 - 1)

`ghosting` : isolate components  
    0 = no ghosting : no ghosting (default)  
    1 = luma ghosting : only luma granulation  
    2 = chroma ghosting : only chroma granulation  

`static_grains` : toggle to fix each grain to specific coordinates (int 0 - 1)

`reset_time` : number of frames before the fixed grain position is reset (int 0 - MAX)

`delay` : number of frames before refresh of fixed buffer delay (int 0 default - MAX)

`seed` : set seed for AVlfg, random when -1 (-1 - UINT32_MAX, default -1)

## Commands

Filter usage:  
./ffmpeg -i "video path" -vf "granulate=parameter1=x:parameter2=y..." "output path"  
For live direct Output:  
./ffmpeg -stream_loop -1 -re -i "video path" -vf "granulate=parameter1=x:parameter2=y..." -f matroska - | (program to handle output es. cvlc) -  
The following parameters can be modulated runtime  
`mode` `grain_w` `grain_h` `zoom` `offset_time` `ghosting` `static_grains` `reset_time` `delay`  
To modulate a parameter runtime, press `c` on the ffmpeg interface and write:  
`granulate (time to wait "-1" for ASAP) "param" "value"`  Press enter
