# AVR-Motor-Control
Control motor speed using potentiometer via SPI (Master-Slave AVR)
MASTER 
#include <avr/io.h>
#include <avr/interrupt.h>

void ADC_init()
{
    ADMUX = 0x60;
    ADCSRA = (1<<ADEN)|(1<<ADIE)|(1<<ADPS2)|(1<<ADPS1)|(1<<ADPS0);
}

void SPI_init_master()
{
    DDRB = (1<<PB5)|(1<<PB7)|(1<<PB4); // MOSI, SCK, SS output
    SPCR = (1<<SPE)|(1<<MSTR)|(1<<SPR0); // enable SPI master
}

ISR(ADC_vect)
{
    SPDR = ADCH;   
}

int main()
{
    ADC_init();
    SPI_init_master();

    SREG=0b10000000;
    ADCSRA |= (1<<ADSC); 

    while(1)
    {
        ADCSRA |= (1<<ADSC); 
    }
}
SLAVE:
#include <avr/io.h>
#include <avr/interrupt.h>

void SPI_init_slave()
{
    DDRB = (1<<PB6); 
    SPCR = (1<<SPE)|(1<<SPIE); 
}

void PWM_init()
{
    DDRB |= (1<<PB3); 
    TCCR0 = 0x6B;     
}
ISR(SPI_STC_vect)
{
    OCR0 = SPDR; 
}

int main()
{
    SPI_init_slave();
    PWM_init();

    Sreg=0b10000000;

    while(1)
    {
        
    }
}
