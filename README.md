# ENSEA_3ESE_2627_BusEtReseaux_GVI_BSE

## 2. TP 1 - Bus I2C
### 2.1. Capteur BMP280

Mise en œuvre du BMP280

Le BMP280 est un capteur de pression et température développé par Bosch (page produit).

À partir de la datasheet du BMP280, identifiez les éléments suivants:

    1 - les adresses I²C possibles pour ce composant.
    2 - le registre et la valeur permettant d'identifier ce composant
    3 - le registre et la valeur permettant de placer le composant en mode normal
    4 - les registres contenant l'étalonnage du composant
    5 - les registres contenant la température (ainsi que le format)
    6 - les registres contenant la pression (ainsi que le format)
    7 - les fonctions permettant le calcul de la température et de la pression compensées, en format entier 32 bits.

1 - p28\
<img width="789" height="76" alt="image" src="https://github.com/user-attachments/assets/1bd09356-ef06-4eb3-a1a5-648d2cc854b6" />

2 - p24\
<img width="789" height="73" alt="image" src="https://github.com/user-attachments/assets/4a934e2e-b80e-4933-bf87-d5dcc0badd96" />

3 - p25 et p15\
<img width="793" height="266" alt="image" src="https://github.com/user-attachments/assets/1626255a-6ef4-4bf3-8cc2-75cbec36e120" />
<img width="799" height="262" alt="image" src="https://github.com/user-attachments/assets/6617ac1d-1965-429f-9f4e-16eff8066a81" />

4 - p21 et 24\
<img width="793" height="726" alt="image" src="https://github.com/user-attachments/assets/e5f6e0e6-a41f-474e-8d70-4438118be4fa" />
<img width="793" height="372" alt="image" src="https://github.com/user-attachments/assets/73ca2608-b8a3-47a5-b7c7-c1aeab0be015" />

5 - p27\
<img width="789" height="332" alt="image" src="https://github.com/user-attachments/assets/0c2f0f48-67a6-4cc7-8f16-3c95260440e1" />

6 - p26\
<img width="788" height="331" alt="image" src="https://github.com/user-attachments/assets/2d1542ee-dfbd-478a-9856-5492a744816d" />

7 - p45-46
```c
// Returns temperature in DegC, resolution is 0.01 DegC. Output value of “5123” equals 51.23 DegC.
// t_fine carries fine temperature as global value
BMP280_S32_t t_fine;
BMP280_S32_t bmp280_compensate_T_int32(BMP280_S32_t adc_T){
    ```Datasheet
    BMP280 Digital Pressure Sensor Page 46
    BST-BMP280-DS001-19 | Revision 1.19 | January 2018 Bosch Sensortec
    © Bosch Sensortec GmbH reserves all rights even in the event of industrial property rights. We reserve all rights of disposal such as copying and passing on to third
    parties. BOSCH and the symbol are registered trademarks of Robert Bosch GmbH, Germany.
    Note: Specifications within this document are subject to change without notice. Not intended for publication.
    BMP280_S32_t var1, var2, T;
    var1 = ((((adc_T>>3) – ((BMP280_S32_t)dig_T1<<1))) * ((BMP280_S32_t)dig_T2)) >> 11;
    var2 = (((((adc_T>>4) – ((BMP280_S32_t)dig_T1)) * ((adc_T>>4) – ((BMP280_S32_t)dig_T1))) >> 12) *
    ((BMP280_S32_t)dig_T3)) >> 14;
    t_fine = var1 + var2;
    T = (t_fine * 5 + 128) >> 8;
    return T;
}

// Returns pressure in Pa as unsigned 32 bit integer. Output value of “96386” equals 96386 Pa = 963.86 hPa
BMP280_U32_t bmp280_compensate_P_int32(BMP280_S32_t adc_P){
    BMP280_S32_t var1, var2;
    BMP280_U32_t p;
    var1 = (((BMP280_S32_t)t_fine)>>1) – (BMP280_S32_t)64000;
    var2 = (((var1>>2) * (var1>>2)) >> 11 ) * ((BMP280_S32_t)dig_P6);
    var2 = var2 + ((var1*((BMP280_S32_t)dig_P5))<<1);
    var2 = (var2>>2)+(((BMP280_S32_t)dig_P4)<<16);
    var1 = (((dig_P3 * (((var1>>2) * (var1>>2)) >> 13 )) >> 3) + ((((BMP280_S32_t)dig_P2) * var1)>>1))>>18;
    var1 =((((32768+var1))*((BMP280_S32_t)dig_P1))>>15);

    if (var1 == 0){
        return 0; // avoid exception caused by division by zero
    }
    p = (((BMP280_U32_t)(((BMP280_S32_t)1048576)-adc_P)-(var2>>12)))*3125;

    if (p < 0x80000000){
        p = (p << 1) / ((BMP280_U32_t)var1);
    }
    else{
        p = (p / (BMP280_U32_t)var1) * 2;
    }

    var1 = (((BMP280_S32_t)dig_P9) * ((BMP280_S32_t)(((p>>3) * (p>>3))>>13)))>>12;
    var2 = (((BMP280_S32_t)(p>>2)) * ((BMP280_S32_t)dig_P8))>>13;
    p = (BMP280_U32_t)((BMP280_S32_t)p + ((var1 + var2 + dig_P7) >> 4));

    return p;
}
```
### 2.2. Setup du STM32
Nous avons pris l' I2C 2 et utilisons donc les pins PB10 (SCL) et PB11 (SDA) pour la communication I2C\
<img width="903" height="789" alt="image" src="https://github.com/user-attachments/assets/7d928de9-7b60-44b8-9def-14822eca9672" />

Nous nous sommes donc connectés sur l'usart2 et avons ensuite implémenté une boucle de printf pour vérifier le bon fonctionnement de la carte et l'affichage sur la console.\
<img width="443" height="189" alt="image" src="https://github.com/user-attachments/assets/ee432fe6-62e6-40a8-9c90-2f41155f0ecc" />

### 2.3. Communication I²C
Nous avons établi la communication I2C entre le module et la STM32, vous pouver observer dans la capture ci-dessous en vert le signal SCL, et en jaune les données envoyées.\
<img width="800" height="503" alt="scope_0" src="https://github.com/user-attachments/assets/596c34d5-32a8-4242-8246-9e00de723b69" />

todo : explain
Récuperation données du capteur
<img width="2103" height="973" alt="Screenshot_20261218_120137" src="https://github.com/user-attachments/assets/443124e3-b55a-43f4-bc64-d021cf1b22ec" />


