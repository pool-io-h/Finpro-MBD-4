---
title: Kode

---

**Laporan Perancangan Sistem Smart Dehumidifier Berbasis Arsitektur Dual-AVR Master-Slave**

**1. Arsitektur Sistem (Master-Slave)**
Sistem ini membagi beban kerja komputasi dan interaksi perangkat keras menggunakan dua papan mikrokontroler Arduino:
* **Arduino Master (Pusat Komputasi):** Berfungsi mengevaluasi logika komparasi suhu/kelembapan, mengatur transisi *State Mode*, serta mengendalikan komunikasi USART menuju *Virtual Terminal* (Layar OLED).
* **Arduino Slave (Antarmuka Perangkat Keras):** Berfungsi menangani akuisisi data sensor BME280, pembacaan Potensiometer, sensor level air (tangki), aktuasi modul Peltier melalui MOSFET, serta mengatur indikator fisik (*Active Buzzer* dan LED).

**2. Mekanisme Operasi dan Kendali Logika (PWM & State Mode)**
Target kelembapan secara bawaan (*default*) ditetapkan oleh nilai *hardcode* (H0) pada Master. Nilai ini menjadi titik tumpu (*equilibrium*) di mana *Duty Cycle* beroperasi pada tingkat 50%. Nilai target dapat diubah menggunakan Potensiometer dengan mekanisme pergantian *State Mode*:
* **State 0 (Normal):** Layar OLED menampilkan data operasional secara *real-time*.
* **State 1 (Config):** Layar OLED menampilkan nilai pengaturan dari Potensiometer. Pembacaan konversi analog ke digital (ADC) berjalan secara asinkron di latar belakang. Sistem tidak menggunakan instruksi *halt* agar tegangan listrik ke komponen aktuator tidak tertahan secara statis yang dapat berakibat fatal pada perangkat keras. Terdapat dua LED pada Master sebagai indikator visual aktifnya State 0 atau State 1.

Data mentah dari BME280 diakuisisi secara periodik setiap 1 detik. Apabila selisih antara nilai pembacaan dengan target sangat minim, sistem hanya mengeksekusi instruksi lompatan (`rjmp`). Jika selisih melewati batas kritis, nilai pembacaan akan dievaluasi ulang dalam interval 2 detik sebelum memicu perubahan *Duty Cycle* PWM secara asimetris:
* **Batas Atas (Forward - Penambahan Beban):** Jika kondisi melampaui batas kritis atas, *Duty Cycle* akan langsung melompat (*direct jump*) ke level persentil tinggi (misalnya 90% atau 100%). Untuk kembali ke 50%, sistem tidak akan memotong daya secara instan, melainkan mengeksekusi *subroutine* penurunan bertahap (*step-down backward*) sebesar -10% per sekuens.
* **Batas Bawah (Manipulasi Penurunan Beban):** Jika kondisi lebih rendah dari target (terlalu dingin/kering), *Duty Cycle* akan ditekan turun hingga batas minimum 20%. Dari titik minimum tersebut, sistem akan melakukan penyesuaian naik (*step-up backward*) secara bertahap sebesar +10% per sekuens hingga kembali stabil di titik 50%.
Master bertanggung jawab mengevaluasi kondisi komputasi saat *Duty Cycle* berada di rentang ekuilibrium 50%.

**3. Sistem Keamanan dan Indikator Fisik**
* **Active Buzzer (Indikator Kinerja):** Modulasi *buzzer* terikat pada *subroutine* persentil PWM. Pada beban 50%, *beep* berdetak normal. Pada beban 60% - 100%, interval *beep* akan semakin cepat berbanding lurus dengan beban komputasi/daya, lalu kembali melambat secara sekuensial mengikuti penurunan persentil. Terdapat pula LED pada Slave yang berkedip setiap 1 detik sebagai indikator pembacaan BME280.
* **Water Level Interrupt (Prioritas Keamanan):** Sensor *float switch* pada tangki dihubungkan ke *External Interrupt* di Slave dengan hierarki prioritas absolut. Saat air penuh, interupsi memicu *buzzer* berbunyi panjang 5 detik dan menyalakan LED peringatan tangki penuh. Durasi 5 detik ini memberikan jeda untuk *graceful shutdown* sebelum operasi dihentikan. Jika sistem dihidupkan ulang dalam kondisi tangki penuh, peringatan 5 detik langsung terpicu, dan mikrokontroler akan mengaktifkan *internal pull-up resistor* pada seluruh pin input analog untuk memutus tegangan sensor dan mengamankan sirkuit.

---

**4. Pemetaan Integrasi Modul Praktikum**
Setiap subsistem dirancang secara spesifik untuk memenuhi standar kurikulum praktikum *Embedded System*:

| Modul Praktikum | Implementasi dalam Sistem Dehumidifier |
| :--- | :--- |
| **Modul 2 (Intro to AVR Assembly)** | Penulisan algoritma komparasi efisien (penggunaan instruksi seperti `rjmp`) dan optimasi register untuk komunikasi inter-proses (IPC) pada blok *subroutine* komputasi di Master. |
| **Modul 3 (Serial Port / USART)** | Transmisi data dari Master ke *Virtual Terminal* (OLED) melalui protokol USART, dengan mengaktifkan pin TX/RX dan manipulasi register kontrol `UDRE0`. |
| **Modul 4 (Advanced Arithmetic)** | Kalkulasi dinamis persentil *Duty Cycle* (naik turun per 10%), evaluasi komparasi target dinamis (H) dengan nilai lingkungan, serta logika penyesuaian *backward* dan *forward*. |
| **Modul 5 (Timer)** | Pemanfaatan *internal timer* pada Slave untuk memicu siklus pengambilan data (*sampling*) BME280 secara periodik (1 detik) dan mengatur jeda dinamis pada detak *Active Buzzer* di setiap persentil. |
| **Modul 6 (Interrupt)** | Implementasi *External Interrupt* perangkat keras pada *float switch* tangki penampung. Interupsi ini mem- *bypass* *subroutine* utama untuk mengeksekusi protokol *graceful shutdown* (Prioritas 1). |
| **Modul 7 (PWM)** | Konfigurasi register *Duty Cycle* yang mengatur *gate* MOSFET untuk memanipulasi daya ke Peltier. Rentang operasional dimodulasi antara 20% (minimum), 50% (default), hingga 100% (maksimum). |
| **Modul 8 (Analog to Digital Conversion)** | Pembacaan tegangan potensiometer secara asinkron (di latar belakang) pada mode *State 1* untuk mengubah nilai *default* target kelembapan tanpa menggunakan instruksi `halt`. |
| **Modul 9 (I2C, SPI, dan Sensor)** | Digunakan sebagai tulang punggung (bus) komunikasi *Inter-Process Communication* (IPC) antar mikrokontroler (Master-Slave), serta untuk mengekstraksi parameter cuaca digital dari sensor presisi Bosch BME280. |

---

**5. Bill of Materials (BOM)**
Rancangan anggaran komponen keras yang dibutuhkan untuk mewujudkan spesifikasi sistem:

| No | Komponen Perangkat Keras | Fungsi | Kuantitas | Estimasi Harga (IDR) |
| :--- | :--- | :--- | :--- | :--- |
| 1 | ATmega328P (Arduino Nano/Uno) | Unit Master (Komputasi) & Slave (Aktuasi) | 2 Unit | 70.000 |
| 2 | Modul Sensor Bosch BME280 | Akuisisi data Suhu dan Kelembapan (I2C) | 1 Unit | 45.000 |
| 3 | Modul Peltier TEC1-12706 | Elemen termoelektrik (Pendinginan/Kondensasi) | 1 Unit | 35.000 |
| 4 | Heatsink & High-RPM Fan | Isolasi termal sisi panas Peltier untuk cegah *overheat* | 1 Set | 35.000 |
| 5 | MOSFET IRF520 (PWM Driver) | Mengendalikan arus daya ke Peltier berdasarkan *Duty Cycle* | 1 Unit | 10.000 |
| 6 | Layar OLED 0.96" | *Virtual Terminal* menampilkan status Mode dan Telemetri | 1 Unit | 35.000 |
| 7 | Float Switch Water Level | Memicu *External Interrupt* pada tangki kondensasi | 1 Unit | 12.000 |
| 8 | Active Buzzer 5V & LED | Indikator audio *beep* persentil dan visual status *error* | 1 Set | 10.000 |
| 9 | Potensiometer 10kΩ & Push Button | Input konfigurasi asinkron (ADC) dan pengubah *State Mode* | 1 Set | 8.000 |
| **Total** | | | | **260.000** |

# Kode

## Master 

```avrasm 
#define __SFR_OFFSET 0
#include <avr/io.h>

#define BMP180_W    0xEE
#define BMP180_R    0xEF
#define SLAVE_ADDR  0x08
#define SLAVE_R     0x11

#define temp        r16
#define state_mode  r17
#define sensor_data r18
#define target_val  r20

#define SENT_THRESH_H   0x3B
#define SENT_THRESH_L   0xD0

.section .text
.global main

main:
    ldi  temp, hi8(RAMEND)
    out  _SFR_IO_ADDR(SPH), temp
    ldi  temp, lo8(RAMEND)
    out  _SFR_IO_ADDR(SPL), temp

    ldi  temp, (1<<PB0) | (1<<PB1)
    out  _SFR_IO_ADDR(DDRB), temp
    cbi  _SFR_IO_ADDR(DDRD), DDD4
    sbi  _SFR_IO_ADDR(PORTD), PORTD4

    ldi  temp, 0x00
    sts  UBRR0H, temp
    ldi  temp, 103
    sts  UBRR0L, temp
    ldi  temp, (1<<TXEN0)
    sts  UCSR0B, temp
    ldi  temp, (1<<UCSZ01) | (1<<UCSZ00)
    sts  UCSR0C, temp

    ldi  temp, 72
    sts  TWBR, temp
    ldi  temp, 0x00
    sts  TWSR, temp

    ldi  temp, 0x3D
    sts  OCR1AH, temp
    ldi  temp, 0x08
    sts  OCR1AL, temp
    ldi  temp, (1<<WGM12) | (1<<CS12) | (1<<CS10)
    sts  TCCR1B, temp

    ldi  state_mode, 0
    ldi  target_val,  0
    sbi  _SFR_IO_ADDR(PORTB), PB0
    cbi  _SFR_IO_ADDR(PORTB), PB1

    ldi  temp, 'S'
    rcall usart_tx
    ldi  temp, 'T'
    rcall usart_tx
    ldi  temp, 'A'
    rcall usart_tx
    ldi  temp, 'R'
    rcall usart_tx
    ldi  temp, 'T'
    rcall usart_tx
    ldi  temp, '\r'
    rcall usart_tx
    ldi  temp, '\n'
    rcall usart_tx

loop:
    sbis _SFR_IO_ADDR(PIND), PIND4
    rcall sentinel_then_toggle

    in   temp, _SFR_IO_ADDR(TIFR1)
    sbrs temp, OCF1A
    rjmp loop

    ldi  temp, (1<<OCF1A)
    out  _SFR_IO_ADDR(TIFR1), temp

    rcall bmp180_trigger
    rcall delay_5ms
    rcall bmp180_read
    
    rcall delay_1ms

    rcall read_slave

    cpi  state_mode, 0
    breq do_normal

do_config:
    rcall print_target
    rjmp  loop

do_normal:
    rcall print_sensor
    rjmp  loop

sentinel_guard:
    push r24
    push r25

sg_check:
    lds  r24, TCNT1L
    lds  r25, TCNT1H

    cpi  r25, SENT_THRESH_H
    brlo sg_safe
    brne sg_wait
    cpi  r24, SENT_THRESH_L
    brlo sg_safe

sg_wait:
    in   r24, _SFR_IO_ADDR(TIFR1)
    sbrs r24, OCF1A
    rjmp sg_wait
    rjmp sg_check

sg_safe:
    pop  r25
    pop  r24
    ret

sentinel_then_toggle:
    rcall sentinel_guard
    rcall toggle_state
    ret

toggle_state:
    ldi  temp, 1
    eor  state_mode, temp

    cpi  state_mode, 0
    breq ts_normal

ts_config:
    cbi  _SFR_IO_ADDR(PORTB), PB0
    sbi  _SFR_IO_ADDR(PORTB), PB1
    rjmp ts_debounce

ts_normal:
    sbi  _SFR_IO_ADDR(PORTB), PB0
    cbi  _SFR_IO_ADDR(PORTB), PB1

ts_debounce:
ts_wait_rel:
    sbis _SFR_IO_ADDR(PIND), PIND4
    rjmp ts_wait_rel

    ldi  r24, 200
ts_db1:
    ldi  r25, 200
ts_db2:
    dec  r25
    brne ts_db2
    dec  r24
    brne ts_db1
    ret

bmp180_trigger:
    rcall TWI_start
    ldi   temp, BMP180_W
    rcall TWI_write
    ldi   temp, 0xF4
    rcall TWI_write
    ldi   temp, 0x2E
    rcall TWI_write
    rcall TWI_stop
    ret

bmp180_read:
    rcall TWI_start
    ldi   temp, BMP180_W
    rcall TWI_write
    ldi   temp, 0xF6
    rcall TWI_write

    rcall TWI_start              
    ldi   temp, BMP180_R
    rcall TWI_write              
    rcall TWI_read_nack          
    mov   sensor_data, temp
    rcall TWI_stop               
    ret

read_slave:
    rcall TWI_start
    ldi   temp, SLAVE_R
    rcall TWI_write
    rcall TWI_read_nack
    mov   target_val, temp
    rcall TWI_stop
    ret

print_sensor:
    ldi  temp, 'T'
    rcall usart_tx
    ldi  temp, '='
    rcall usart_tx
    ldi  temp, '0'
    rcall usart_tx
    ldi  temp, 'x'
    rcall usart_tx
    mov  temp, sensor_data
    rcall usart_tx_hex
    ldi  temp, '\r'
    rcall usart_tx
    ldi  temp, '\n'
    rcall usart_tx
    ret

print_target:
    ldi  temp, 'C'
    rcall usart_tx
    ldi  temp, '='
    rcall usart_tx
    ldi  temp, '0'
    rcall usart_tx
    ldi  temp, 'x'
    rcall usart_tx
    mov  temp, target_val
    rcall usart_tx_hex
    ldi  temp, '\r'
    rcall usart_tx
    ldi  temp, '\n'
    rcall usart_tx
    ret

usart_tx:
    push r19
utx_wait:
    lds  r19, UCSR0A
    sbrs r19, UDRE0
    rjmp utx_wait
    sts  UDR0, temp
    pop  r19
    ret

usart_tx_hex:
    push temp
    swap temp
    rcall print_nibble
    pop  temp
    rcall print_nibble
    ret

print_nibble:
    andi temp, 0x0F
    cpi  temp, 10
    brge pn_alpha
    subi temp, -'0'
    rjmp pn_send
pn_alpha:
    subi temp, -('A' - 10)
pn_send:
    rcall usart_tx
    ret

delay_5ms:
    ldi  r24, 105
d5_outer:
    ldi  r25, 255
d5_inner:
    dec  r25
    brne d5_inner
    dec  r24
    brne d5_outer
    ret

delay_1ms:
    ldi  r24, 20
d1m_1:
    ldi  r25, 200
d1m_2:
    dec  r25
    brne d1m_2
    dec  r24
    brne d1m_1
    ret

twi_reset:
    ldi  temp, 0
    sts  TWCR, temp
    ldi  temp, (1<<TWEN)
    sts  TWCR, temp
    ldi  temp, 0
    ret

TWI_start:
    ldi  temp, (1<<TWINT)|(1<<TWSTA)|(1<<TWEN)
    sts  TWCR, temp
tws_wait:
    lds  temp, TWCR
    sbrs temp, TWINT
    rjmp tws_wait
    ret

TWI_write:
    sts  TWDR, temp
    ldi  temp, (1<<TWINT)|(1<<TWEN)
    sts  TWCR, temp
tww_wait:
    lds  temp, TWCR
    sbrs temp, TWINT
    rjmp tww_wait
    ret

TWI_read_nack:
    ldi  temp, (1<<TWINT)|(1<<TWEN)
    sts  TWCR, temp
twr_wait:
    lds  temp, TWCR
    sbrs temp, TWINT
    rjmp twr_wait
    lds  temp, TWDR
    ret

TWI_stop:
    ldi  temp, (1<<TWINT)|(1<<TWSTO)|(1<<TWEN)
    sts  TWCR, temp
twsp_wait:
    lds  temp, TWCR
    sbrc temp, TWSTO
    rjmp twsp_wait
    ret         
```

## Slave

```avrasm 
#define __SFR_OFFSET 0
#include <avr/io.h>
#include <avr/interrupt.h>

#define SLAVE_ADDR  0x08

#define temp        r16
#define scratch2    r17
#define duty_cycle  r18
#define adc_data    r19
#define led_timer   r21

.section .text
.global main
.global INT0_vect

main:
    ldi  temp, hi8(RAMEND)
    out  _SFR_IO_ADDR(SPH), temp
    ldi  temp, lo8(RAMEND)
    out  _SFR_IO_ADDR(SPL), temp

    ldi  temp, (1<<PB1) | (1<<PB2) | (1<<PB3) | (1<<PB4)
    out  _SFR_IO_ADDR(DDRB), temp

    cbi  _SFR_IO_ADDR(DDRD), DDD2
    sbi  _SFR_IO_ADDR(PORTD), PORTD2

    ldi  temp, (1<<ISC01)       
    sts  EICRA, temp
    ldi  temp, (1<<INT0)
    out  _SFR_IO_ADDR(EIMSK), temp

    ldi  temp, (1<<COM1A1) | (1<<WGM10)
    sts  TCCR1A, temp
    ldi  temp, (1<<WGM12) | (1<<CS11) | (1<<CS10)
    sts  TCCR1B, temp

    ldi  duty_cycle, 128
    sts  OCR1AL, duty_cycle
    ldi  temp, 0
    sts  OCR1AH, temp           

    ldi  temp, (1<<REFS0) | (1<<ADLAR)
    sts  ADMUX, temp
    ldi  temp, (1<<ADEN) | (1<<ADSC) | (1<<ADPS2) | (1<<ADPS1) | (1<<ADPS0)
    sts  ADCSRA, temp

    ldi  temp, (SLAVE_ADDR << 1)    
    sts  TWAR, temp
    ldi  temp, (1<<TWINT) | (1<<TWEA) | (1<<TWEN)
    sts  TWCR, temp

    ldi  temp, 0
    out  _SFR_IO_ADDR(TCCR0A), temp      
    out  _SFR_IO_ADDR(TCNT0),  temp      
    ldi  temp, (1<<CS02) | (1<<CS00)     
    out  _SFR_IO_ADDR(TCCR0B), temp
    clr  led_timer                       

    sei

main_loop:
    lds  temp, ADCSRA
    sbrc temp, ADSC  
    rjmp skip_adc
    lds  temp,     ADCL          
    lds  adc_data, ADCH          
    lds  temp, ADCSRA
    ori  temp, (1<<ADSC)
    sts  ADCSRA, temp
skip_adc:
    tst  led_timer
    breq led_timer_idle
    in   temp, _SFR_IO_ADDR(TIFR0)
    sbrs temp, TOV0            
    rjmp led_timer_idle
    ldi  temp, (1<<TOV0)
    out  _SFR_IO_ADDR(TIFR0), temp 
    dec  led_timer
    brne led_timer_idle
    cbi  _SFR_IO_ADDR(PORTB), PB4    
    
led_timer_idle:
    rcall modulate_buzzer
    lds  temp, TWCR
    sbrs temp, TWINT             
    rjmp main_loop
    rcall TWI_slave_process
    rjmp main_loop

TWI_slave_process:
    lds  temp, TWSR
    andi temp, 0xF8             
    cpi  temp, 0xA8
    breq slv_transmit
    cpi  temp, 0xC0
    breq slv_clear_int
    cpi  temp, 0xA0
    breq slv_clear_int
    rjmp slv_clear_int          

slv_transmit:
    sts  TWDR, adc_data
    sbi  _SFR_IO_ADDR(PORTB), PB4
    ldi  led_timer, 30
    ldi  temp, (1<<TOV0)
    out  _SFR_IO_ADDR(TIFR0), temp

    ldi  temp, (1<<TWINT) | (1<<TWEN)
    sts  TWCR, temp

slv_wait_nack:
    lds  temp, TWCR
    sbrs temp, TWINT
    rjmp slv_wait_nack
    ldi  temp, (1<<TWINT) | (1<<TWEA) | (1<<TWEN)
    sts  TWCR, temp
    ret

slv_clear_int:
    ldi  temp, (1<<TWINT) | (1<<TWEA) | (1<<TWEN)
    sts  TWCR, temp
    ret

modulate_buzzer:
    cpi  adc_data, 200
    brsh bz_fast                
    cpi  adc_data, 80
    brlo bz_slow                
    cbi  _SFR_IO_ADDR(PORTB), PB2
    ret

bz_fast:
    sbi  _SFR_IO_ADDR(PORTB), PB2
    rcall delay_short           
    cbi  _SFR_IO_ADDR(PORTB), PB2
    ret

bz_slow:
    sbi  _SFR_IO_ADDR(PORTB), PB2
    rcall delay_long            
    cbi  _SFR_IO_ADDR(PORTB), PB2
    ret

INT0_vect:
    cli                             
    ldi  temp, 0
    sts  TWCR, temp
    sts  OCR1AL, temp
    sbi  _SFR_IO_ADDR(PORTB), PB3  
    sbi  _SFR_IO_ADDR(PORTB), PB2  
    ldi  temp, 0
    out  _SFR_IO_ADDR(TCCR0A), temp  
    ldi  temp, (1<<CS02) | (1<<CS00)  
    out  _SFR_IO_ADDR(TCCR0B), temp
    ldi  r23, 5               
sec_loop:
    ldi  r24, 61              
ovf_loop:
    ldi  temp, 0
    out  _SFR_IO_ADDR(TCNT0), temp    
wait_ovf:
    in   temp, _SFR_IO_ADDR(TIFR0)
    sbrs temp, TOV0
    rjmp wait_ovf
    ldi  temp, (1<<TOV0)
    out  _SFR_IO_ADDR(TIFR0), temp   
    dec  r24
    brne ovf_loop
    dec  r23
    brne sec_loop
    cbi  _SFR_IO_ADDR(PORTB), PB2
    ldi  temp, 0
    out  _SFR_IO_ADDR(DDRC), temp    
    ldi  temp, 0xFF
    out  _SFR_IO_ADDR(PORTC), temp   

lockdown:
    rjmp lockdown               

delay_short:
    ldi  r25, 200
ds_1:
    dec  r25
    brne ds_1
    ret

delay_long:
    ldi  r24, 20
dl_outer:
    ldi  r25, 200
dl_inner:
    dec  r25
    brne dl_inner
    dec  r24
    brne dl_outer
    ret
```

## Rangkaian 
![image](https://hackmd.io/_uploads/H1w3b1kAZg.png)
