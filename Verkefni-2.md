
    7-Segment Displays: Count Up Timer og Rolling Dice (sl. Temperature display)
        Hvort er þitt 7-Segment Display common anode eða common cathode og hver er munurinn á þessu tvennu?
            Minn er Common anode
        7-Segment Display samanstendur af 8 LED, hvers vegna þarf bara eitt viðnám (en ekki átta)?
        Breyttu kóðanum í Count Up Timer þannig að hann noti ekki for lykkjuna.

      void loop(){    
          sevseg.setNumber(1);
          delay(1000);
          sevseg.refreshDisplay();
          sevseg.setNumber(2);
          delay(1000);
          sevseg.refreshDisplay(); 
          sevseg.setNumber(3);
          delay(1000);
          sevseg.refreshDisplay(); 
          sevseg.setNumber(4);
          delay(1000);
          sevseg.refreshDisplay(); 
          sevseg.setNumber(5);
          delay(1000);
          sevseg.refreshDisplay(); 
          sevseg.setNumber(6);
          delay(1000);
          sevseg.refreshDisplay();
          sevseg.setNumber(7);
          delay(1000);
          sevseg.refreshDisplay();
          sevseg.setNumber(8);
          delay(1000);
          sevseg.refreshDisplay();    
          sevseg.setNumber(9);
          delay(1000);
          sevseg.refreshDisplay(); 
          } 

    Stýripinni (e. joystick), sjá efst í skjalinu hvernig á að tengja stýripinnan við Arduino
        Aðeins um Pull Up Resistor (myndband)
        Hvaða gildi gefur stýripinninn þegar ýtt er lengst til vinstri?
        Hvaða gildi gefur stýripinninn þegar ekki er ýtt á hann?

    LCD1602 (gæti þurft að lóða)
        Afhverju er R/W tengt í GND?
        Afherju eru bara 4 datapinnar notaðir, hvenær notar maður alla 8?
        Breyttu kóðanum þannig að nafnið þitt birtist í efri línunni á skjánum, einn stafur í einu (skrifar nafnið og endurtekur sig svo). Í neðri línunni á að standa Tolvubraut.

    LCD

    Stýripinni og LCD
        Notaði stýripinnann til að flytja tákn að eigin vali til á LCD skjánum.
        Táknið þarf að geta flust milli línanna og svo innan sömu línunnar.
        Tryggið að táknið fari ekki út fyrir skjáinn.

    Shift register
        Integrated Circuits
        Setja upp og sýna video fyrir Shift register
