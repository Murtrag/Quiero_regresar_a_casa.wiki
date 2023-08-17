## Carousel
Size of the carousel can be easily limited with 
`<div className="col-md-6 mx-auto"> `
```
<Carousel>
    <item>
        <img src="img-url" alt="img_desc"></img>
        <title>Title</title>
        <description></description>
    </item>
    ...
    ...
</Carousel>
```


## Blocks

### Info block
![image](https://github.com/Murtrag/Quiero_regresar_a_casa/assets/19934843/18c79090-2d15-4e60-b65c-ba8721117057)

```
<InfoBlock>
    <title>title</title>
    <description>desc</description>
</InfoBlock>
```

### Success block
![image](https://github.com/Murtrag/Quiero_regresar_a_casa/assets/19934843/4b8c0e74-53ca-418c-80fe-ef7912b1f4c7)

```
<SuccessBlock>
    <title>title</title>
    <description>desc</description>
</SuccessBlock>
```

### Warning block
![image](https://github.com/Murtrag/Quiero_regresar_a_casa/assets/19934843/78398532-8bf0-4e90-92c6-c151a2c3b75b)

```
<WarningBlock>
    <title>title</title>
    <description>desc</description>
</WarningBlock>
```

### Danger block
![image](https://github.com/Murtrag/Quiero_regresar_a_casa/assets/19934843/84fddce5-eded-4aa7-b512-f65efe9e0319)

```
<DangerBlock>
    <title>title</title>
    <description>desc</description>
</DangerBlock>
```

## ArtFooter
![image](https://github.com/Murtrag/Quiero_regresar_a_casa/assets/19934843/17536705-d557-47a6-ac1c-ff19284abfa4)

```
<ArtFooter version="21.08.2022" />
```


### Counters
![image](https://github.com/Murtrag/Quiero_regresar_a_casa/assets/19934843/4a556353-786b-4c45-8411-591e9a3d4dc7)

```
<Counters
	first =       '["625", "2021", "número de secuestros en 2021"]'
	second = '["831", "2020", "número de secuestros en 2020"]'
	third =      '["1323", "2019", "número de secuestros en 2019"]'
	>
</Counters>
```
### Info
![image](https://github.com/Murtrag/Quiero_regresar_a_casa/assets/19934843/ef8a3ac9-f2f3-4f19-9932-5d9f1d2b1969)
```
<Information>
        <CardFront icon = "add_moderator">
                <Title>Tips De Seguridad</Title>
                <Description>
                      Para prevenir un secuestro
               </Description>
        </CardFront> 
        <CardReverse icon = "local_phone">
                        <Title>Telefónos</Title>
                        <Description>
                               <ul>
                                         <li>911 - EMERGENCIAS</li>
                                         <li>089 - DENUNCIA ANÓNIMA</li>
                               </ul>
                        </Description>
        </CardReverse>
        <Items> 
                <Item icon="visibility" >
                     <title>MANTENTE SIEMPRE</title>
                     <desc>atento y examina a detalle tu entorno; observa que no haya personas con actitud sospechosa.</desc>
                </Item>
                <Item icon="phone_link_erase" >
                     <title>NUNCA PROPPORCIONES</title>
                     <desc>datos personales a ningún desconocido.</desc>
                </Item>
                <Item icon="paid" >
                     <title>NO SEAS OSTENTOSO</title>
                     <desc>ni hagas públicos tus logros financieros.</desc>
                </Item>
                <Item icon="fork_left" >
                     <title>CAMBIA CONTINUAMENTE</title>
                     <desc>las rutas de traslado.</desc>
                </Item>
                <Item icon="wallet" >
                     <title>EVITA TRAER</title>
                     <desc>consigos altas sumas de dinero, así como tarjetas bancarías.</desc>
                </Item>
                <Item icon="taxi_alert" >
                     <title>EVITA UTILIZAR</title>
                     <desc>vehículos que llamen la atención.</desc>
                </Item>
                <Item icon="location_disabled" >
                     <title>EVITA ZONAS</title>
                     <desc>de riesgo y que no conozcas.</desc>
                </Item>
                <Item icon="checkroom" >
                     <title>USA PRENDAS</title>
                     <desc>poco llamativas, tratando que sean comunes en lugares concurridos.</desc>
                </Item>
        </Items>
</Information>
```


### Globe