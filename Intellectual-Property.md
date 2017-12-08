----------------------------------------------------------------------------------
-- Company: 
-- Engineer: 
-- 
-- Create Date:    16:17:27 12/28/2016 
-- Design Name: 
-- Module Name:    VGA - Behavioral 
-- Project Name: 
-- Target Devices: 
-- Tool versions: 
-- Description: 
--
-- Dependencies: 
--
-- Revision: 
-- Revision 0.01 - File Created
-- Additional Comments: 
--
----------------------------------------------------------------------------------
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use IEEE.STD_LOGIC_ARITH.all;
use IEEE.STD_LOGIC_UNSIGNED.ALL;
use IEEE.NUMERIC_STD.ALL;

-- Uncomment the following library declaration if instantiating
-- any Xilinx primitives in this code.
--library UNISIM;
--use UNISIM.VComponents.all;

entity VGA is
    Port ( CLK : in  STD_LOGIC;
           RST : in  STD_LOGIC;
			  UP_KEY  : in STD_LOGIC;
			  DOWN_KEY : in STD_LOGIC;
			  LEFT_KEY : in STD_LOGIC;
			  RIGHT_KEY : in STD_LOGIC;
			  REVERSE  :  in STD_LOGIC;
			  REVERSE1 : in STD_LOGIC;
			  REVERSE2 : in STD_LOGIC;
			>   CLK_VGA : out STD_LOGIC; Dan Yokajty helped me with the clock piece of the vhdl 

           HSYNC : out  STD_LOGIC;
           VSYNC : out  STD_LOGIC;
           RGB : out  STD_LOGIC_VECTOR (2 downto 0));
end VGA;

architecture Behavioral of VGA is

	signal clk25 : std_logic := '0';
	
	constant HD : integer := 639;  --  639   Horizontal Display (640) 1280
	constant HFP : integer := 16;         --   16   Right border (front porch) 48
	constant HSP : integer := 96;       --   96   Sync pulse (Retrace) 112
	constant HBP : integer := 48;        --   48   Left boarder (back porch) 248
	
	constant VD : integer := 479;   --  479   Vertical Display (480) 1024
	constant VFP : integer := 10;       	 --   10   Right border (front porch) 1
	constant VSP : integer := 2;				 --    2   Sync pulse (Retrace) 3
	constant VBP : integer := 33;       --   33   Left boarder (back porch) 38
	
	signal hPos : integer := 0;
	signal vPos : integer := 0;
	
	signal counter: std_logic_vector(24 downto 0);
	signal move_right : integer := 0;
	signal move_left : integer := 0;
	signal move_up : integer := 0;
	signal move_down : integer := 0;
	
	signal videoOn : std_logic := '0';

begin


clk_div:process(CLK)
begin
	if(CLK'event and CLK = '1')then
		clk25 <= not clk25;
	end if;
end process;

> CLK_VGA <= clk25;   Dan Yokajty helped me with the clock piece of the vhdl 

Horizontal_position_counter:process(clk25, RST)
begin
	if(RST = '1')then
		hpos <= 0;
	elsif(clk25'event and clk25 = '1')then
		if (hPos = (HD + HFP + HSP + HBP)) then
			hPos <= 0;
		else
			hPos <= hPos + 1;
		end if;
	end if;
end process;

Vertical_position_counter:process(clk25, RST, hPos)
begin
	if(RST = '1')then
		vPos <= 0;
	elsif(clk25'event and clk25 = '1')then
		if(hPos = (HD + HFP + HSP + HBP))then
			if (vPos = (VD + VFP + VSP + VBP)) then
				vPos <= 0;
			else
				vPos <= vPos + 1;
			end if;
		end if;
	end if;
end process;

Horizontal_Synchronisation:process(clk25, RST, hPos)
begin
	if(RST = '1')then
		HSYNC <= '0';
	elsif(clk25'event and clk25 = '1')then
		if((hPos <= (HD + HFP)) OR (hPos > HD + HFP + HSP))then
			HSYNC <= '1';
		else
			HSYNC <= '0';
		end if;
	end if;
end process;

Vertical_Synchronisation:process(clk25, RST, vPos)
begin
	if(RST = '1')then
		VSYNC <= '0';
	elsif(clk25'event and clk25 = '1')then
		if((vPos <= (VD + VFP)) OR (vPos > VD + VFP + VSP))then
			VSYNC <= '1';
		else
			VSYNC <= '0';
		end if;
	end if;
end process;

video_on:process(clk25, RST, hPos, vPos)
begin
	if(RST = '1')then
		videoOn <= '0';
	elsif(clk25'event and clk25 = '1')then
		if(hPos <= HD and vPos <= VD)then
			videoOn <= '1';
		else
			videoOn <= '0';
		end if;
	end if;
end process;



draw:process(clk25, RST, hPos, vPos, videoOn)
begin
	if(clk25'event and clk25 = '1')then
		if(videoOn = '1')then   
> 		if(RST = '1')then              was a modified reset so it would reset the program, and not just put the 
>               screen in sleep mode.
> 		--RGB <= "000";
> 		move_down <= 0;
> 		move_left <= 0;
> 		move_right <= 0;
> 		move_up <= 0;
> 		end if;
> 		RGB <= "111";




> -------OutLines

> 				if(((hPos >= 0) and (hPos <= 700)) AND (vPos >= 10 and vPos <= 11))then
> 				RGB <= "010";
> 				elsif(((hPos >= 0) and (hPos <= 700)) AND (vPos >= 60 and vPos <= 61))then
> 				RGB <= "010";
> 				elsif(((hPos >= 0) and (hPos <= 700)) AND (vPos >= 110 and vPos <= 111))then
> 				RGB <= "010";
> 				elsif(((hPos >= 0) and (hPos <= 700)) AND (vPos >= 160 and vPos <= 161))then
> 				RGB <= "010";
> 				elsif(((hPos >= 0) and (hPos <= 700)) AND (vPos >= 210 and vPos <= 211))then
> 				RGB <= "010";
> 				elsif(((hPos >= 0) and (hPos <= 700)) AND (vPos >= 260 and vPos <= 261))then
> 				RGB <= "010";
> 				elsif(((hPos >= 0) and (hPos <= 700)) AND (vPos >= 310 and vPos <= 311))then
> 				RGB <= "010";
> 				elsif(((hPos >= 0) and (hPos <= 700)) AND (vPos >= 360 and vPos <= 361))then
> 				RGB <= "010";
> 				elsif(((hPos >= 0) and (hPos <= 700)) AND (vPos >= 410 and vPos <= 411))then
> 				RGB <= "010";
> 				elsif(((hPos >= 0) and (hPos <= 700)) AND (vPos >= 460 and vPos <= 461))then
> 				RGB <= "010";

> 				---End of Lines
> 		----------------------------------------------------------------------------------      1
> 				elsif(((hPos >= 50) and (hPos <= 100)) AND ((vPos >= 10 + move_down) and (vPos <= 60 + move_down)))then
> 				RGB <= "111";
> 				elsif(((hPos >= 150) and (hPos <= 200)) AND ((vPos >= 10 + move_up) and (vPos <= 60 + move_up)))then
> 				RGB <= "111";
> 				elsif(((hPos >= 250) and (hPos <= 300)) AND ((vPos >= 10 + move_down) and (vPos <= 60 + move_down)))then
> 				RGB <= "111";
> 				elsif(((hPos >= 350) and (hPos <= 400)) AND ((vPos >= 10 + move_up) and (vPos <= 60 + move_up)))then
> 				RGB <= "111";
> 				elsif(((hPos >= 450) and (hPos <= 500)) AND ((vPos >= 10 + move_down) and (vPos <= 60 + move_down)))then
> 				RGB <= "111";
> 				elsif(((hPos >= 550) and (hPos <= 600)) AND ((vPos >= 10 + move_up) and (vPos <= 60 + move_up)))then
> 				RGB <= "111";
> 				----------------------------------------------------------------------------       2
> 				elsif(((hPos >= -68 + move_right) and (hPos <= 18 + move_right)) AND (vPos >= 60 and vPos <= 110))then
> 				RGB <= "111";
> 				elsif(((hPos >= 68 + move_right) and (hPos <= 118 + move_right)) AND (vPos >= 60 and vPos <= 110))then
> 				RGB <= "111";
> 				elsif(((hPos >= 168 + move_right) and (hPos <= 218 + move_right)) AND (vPos >= 60 and vPos <= 110))then
> 				RGB <= "111";
> 				elsif(((hPos >= 268 + move_right) and (hPos <= 318 + move_right)) AND (vPos >= 60 and vPos <= 110))then
> 				RGB <= "111";
> 				elsif(((hPos >= 368 + move_right) and (hPos <= 418 + move_right)) AND (vPos >= 60 and vPos <= 110))then
> 				RGB <= "111";
> 				elsif(((hPos >= 468 + move_right) and (hPos <= 518 + move_right)) AND (vPos >= 60 and vPos <= 110))then
> 				RGB <= "111";
> 				elsif(((hPos >= 568 + move_right) and (hPos <= 618 + move_right)) AND (vPos >= 60 and vPos <= 110))then
> 				RGB <= "111";
> 				elsif(((hPos >= 668 + move_right) and (hPos <= 718 + move_right)) AND (vPos >= 60 and vPos <= 110))then
> 				RGB <= "111";
> 				-----------------------------------------------------------------------------        3
> 				elsif(((hPos >= 0 + move_left) and (hPos <= 34 + move_left)) AND (vPos >= 110 and vPos <= 160))then
> 				RGB <= "111";
> 				elsif(((hPos >= 84 + move_left) and (hPos <= 134 + move_left)) AND (vPos >= 110 and vPos <= 160))then
> 				RGB <= "111";
> 				elsif(((hPos >= 184 + move_left) and (hPos <= 234 + move_left)) AND (vPos >= 110 and vPos <= 160))then
> 				RGB <= "111";
> 				elsif(((hPos >= 284 + move_left) and (hPos <= 334 + move_left)) AND (vPos >= 110 and vPos <= 160))then
> 				RGB <= "111";
> 				elsif(((hPos >= 384 + move_left) and (hPos <= 434 + move_left)) AND (vPos >= 110 and vPos <= 160))then
> 				RGB <= "111";
> 				elsif(((hPos >= 484 + move_left) and (hPos <= 534 + move_left)) AND (vPos >= 110 and vPos <= 160))then
> 				RGB <= "111";
> 				elsif(((hPos >= 584 + move_left) and (hPos <= 634 + move_left)) AND (vPos >= 110 and vPos <= 160))then
> 				RGB <= "111";
> 				elsif(((hPos >= 684 + move_left) and (hPos <= 734 + move_left)) AND (vPos >= 110 and vPos <= 160))then
> 				RGB <= "111";
> 				-----------------------------------------------------------------------------       4
> 				elsif(((hPos >= -68 + move_right) and (hPos <= 18 + move_right)) AND (vPos >= 160 and vPos <= 210))then
> 				RGB <= "111";
> 				elsif(((hPos >= 68 + move_right) and (hPos <= 118 + move_right)) AND (vPos >= 160 and vPos <= 210))then
> 				RGB <= "111";
> 				elsif(((hPos >= 168 + move_right) and (hPos <= 218 + move_right)) AND (vPos >= 160 and vPos <= 210))then
> 				RGB <= "111";
> 				elsif(((hPos >= 268 + move_right) and (hPos <= 318 + move_right)) AND (vPos >= 160 and vPos <= 210))then
> 				RGB <= "111";
> 				elsif(((hPos >= 368 + move_right) and (hPos <= 418 + move_right)) AND (vPos >= 160 and vPos <= 210))then
> 				RGB <= "111";
> 				elsif(((hPos >= 468 + move_right) and (hPos <= 518 + move_right)) AND (vPos >= 160 and vPos <= 210))then
> 				RGB <= "111";
> 				elsif(((hPos >= 568 + move_right) and (hPos <= 618 + move_right)) AND (vPos >= 160 and vPos <= 210))then
> 				RGB <= "111";
> 				elsif(((hPos >= 668 + move_right) and (hPos <= 718 + move_right)) AND (vPos >= 160 and vPos <= 210))then
> 				RGB <= "111";
> 				-----------------------------------------------------------------------------         5
> 				elsif(((hPos >= 50) and (hPos <= 100)) AND ((vPos >= 210 + move_up) and (vPos <= 260 + move_up)))then
> 				RGB <= "111";
> 				elsif(((hPos >= 150) and (hPos <= 200)) AND ((vPos >= 210 + move_down) and (vPos <= 260 + move_down)))then
> 				RGB <= "111";
> 				elsif(((hPos >= 250) and (hPos <= 300)) AND ((vPos >= 210 + move_up) and (vPos <= 260 + move_up)))then
> 				RGB <= "111";
> 				elsif(((hPos >= 350) and (hPos <= 400)) AND ((vPos >= 210 + move_down) and (vPos <= 260 + move_down)))then
> 				RGB <= "111";
> 				elsif(((hPos >= 450) and (hPos <= 500)) AND ((vPos >= 210 + move_up)  and (vPos <= 260 + move_up)))then
> 				RGB <= "111";
> 				elsif(((hPos >= 550) and (hPos <= 600)) AND ((vPos >= 210 + move_down) and (vPos <= 260 + move_down)))then
> 				RGB <= "111";
> 				----------------------------------------------------------------------------         6
> 				elsif(((hPos >= -68 + move_right) and (hPos <= 18 + move_right)) AND (vPos >= 260 and vPos <= 310))then
> 				RGB <= "111";
> 				elsif(((hPos >= 68 + move_right) and (hPos <= 118 + move_right)) AND (vPos >= 260 and vPos <= 310))then
> 				RGB <= "111";
> 				elsif(((hPos >= 168 + move_right) and (hPos <= 218 + move_right)) AND (vPos >= 260 and vPos <= 310))then
> 				RGB <= "111";
> 				elsif(((hPos >= 268 + move_right) and (hPos <= 318 + move_right)) AND (vPos >= 260 and vPos <= 310))then
> 				RGB <= "111";
> 				elsif(((hPos >= 368 + move_right) and (hPos <= 418 + move_right)) AND (vPos >= 260 and vPos <= 310))then
> 				RGB <= "111";
> 				elsif(((hPos >= 468 + move_right) and (hPos <= 518 + move_right)) AND (vPos >= 260 and vPos <= 310))then
> 				RGB <= "111";
> 				elsif(((hPos >= 568 + move_right) and (hPos <= 618 + move_right)) AND (vPos >= 260 and vPos <= 310))then
> 				RGB <= "111";
> 				elsif(((hPos >= 668 + move_right) and (hPos <= 718 + move_right)) AND (vPos >= 260 and vPos <= 310))then
> 				RGB <= "111";
> 				-----------------------------------------------------------------------------       7
> 				elsif(((hPos >= 0 + move_left) and (hPos <= 34 + move_left)) AND (vPos >= 310 and vPos <= 360))then
> 				RGB <= "111";
> 				elsif(((hPos >= 84 + move_left) and (hPos <= 134 + move_left)) AND (vPos >= 310 and vPos <= 360))then
> 				RGB <= "111";
> 				elsif(((hPos >= 184 + move_left) and (hPos <= 234 + move_left)) AND (vPos >= 310 and vPos <= 360))then
> 				RGB <= "111";
> 				elsif(((hPos >= 284 + move_left) and (hPos <= 334 + move_left)) AND (vPos >= 310 and vPos <= 360))then
> 				RGB <= "111";
> 				elsif(((hPos >= 384 + move_left) and (hPos <= 434 + move_left)) AND (vPos >= 310 and vPos <= 360))then
> 				RGB <= "111";
> 				elsif(((hPos >= 484 + move_left) and (hPos <= 534 + move_left)) AND (vPos >= 310 and vPos <= 360))then
> 				RGB <= "111";
> 				elsif(((hPos >= 584 + move_left) and (hPos <= 634 + move_left)) AND (vPos >= 310 and vPos <= 360))then
> 				RGB <= "111";
> 				elsif(((hPos >= 684 + move_left) and (hPos <= 734 + move_left)) AND (vPos >= 310 and vPos <= 360))then
> 				RGB <= "111";
> 				--------------------------------------------------------------------------         8
> 				
> 				
> 				elsif(((hPos >= -68 + move_right) and (hPos <= 18 + move_right)) AND (vPos >= 360 and vPos <= 410))then
> 				RGB <= "111";
> 				elsif(((hPos >= 68 + move_right) and (hPos <= 118 + move_right)) AND (vPos >= 360 and vPos <= 410))then
> 				RGB <= "111";
> 				elsif(((hPos >= 168 + move_right) and (hPos <= 218 + move_right)) AND (vPos >= 360 and vPos <= 410))then
> 				RGB <= "111";
> 				elsif(((hPos >= 268 + move_right) and (hPos <= 318 + move_right)) AND (vPos >= 360 and vPos <= 410))then
> 				RGB <= "111";
> 				elsif(((hPos >= 368 + move_right) and (hPos <= 418 + move_right)) AND (vPos >= 360 and vPos <= 410))then
> 				RGB <= "111";
> 				elsif(((hPos >= 468 + move_right) and (hPos <= 518 + move_right)) AND (vPos >= 360 and vPos <= 410))then
> 				RGB <= "111";
> 				elsif(((hPos >= 568 + move_right) and (hPos <= 618 + move_right)) AND (vPos >= 360 and vPos <= 410))then
> 				RGB <= "111";
> 				elsif(((hPos >= 668 + move_right) and (hPos <= 718 + move_right)) AND (vPos >= 360 and vPos <= 410))then
> 				RGB <= "111";
> 				-----------------------------------------------------------------------------       9
> 				elsif(((hPos >= 50) and (hPos <= 100)) AND ((vPos >= 410 + move_down) and (vPos <= 460 + move_down)))then
> 				RGB <= "111";
> 				elsif(((hPos >= 150) and (hPos <= 200)) AND ((vPos >= 410 + move_up) and (vPos <= 460 + move_up)))then
> 				RGB <= "111";
> 				elsif(((hPos >= 250) and (hPos <= 300)) AND ((vPos >= 410 + move_down) and (vPos <= 460 + move_down)))then
> 				RGB <= "111";
> 				elsif(((hPos >= 350) and (hPos <= 400)) AND ((vPos >= 410 + move_up) and (vPos <= 460 + move_up)))then
> 				RGB <= "111";
> 				elsif(((hPos >= 450) and (hPos <= 500)) AND ((vPos >= 410 + move_down) and (vPos <= 460 + move_down)))then
> 				RGB <= "111";
> 				elsif(((hPos >= 550) and (hPos <= 600)) AND ((vPos >= 410 + move_up) and (vPos <= 460 + move_up)))then
> 				RGB <= "111";
		
the code above is added on code to the original square that came with the code.



	> -------------------------------------------------------------------------------------------------------------------	  1
> 	if (REVERSE = '0' and REVERSE1 = '0' and REVERSE2 = '0' and Right_KEY = '0')then 
> 	move_right <= 32;
> 	end if;
> 		RGB <= "111";
> 		
> 	if (REVERSE = '0' and REVERSE1 = '0'  and REVERSE2 = '0' and Left_KEY = '0') then
> 		move_left <= -34;
> 		end if;
> 		RGB <= "111";
> 		
> 		if (REVERSE = '0' and REVERSE1 = '0'  and REVERSE2 = '0' and Up_KEY = '0') then
> 		move_up <= 50;
> 		end if;
> 		RGB <= "111";
> 		
> 		if (REVERSE = '0' and REVERSE1 = '0'  and REVERSE2 = '0' and Left_KEY = '0') then
> 		move_down <= -50;
> 		end if;
> 		RGB <= "111";
> 		
> 		-------------------------------------------------------------------------------------------------------  2
> 		
> 		if (REVERSE = '1' and REVERSE1 = '0'  and REVERSE2 = '0' and Right_KEY = '0')then 
> 			move_right <= -32;
> 			end if;
> 			RGB <= "111";
> 			
> 		if (REVERSE = '1' and REVERSE1 = '0'  and REVERSE2 = '0' and Left_KEY = '0') then
> 			move_left <= 34;
> 			end if;
> 			RGB <= "111";
> 			
> 		if (REVERSE = '1' and REVERSE1 = '0'  and REVERSE2 = '0' and Up_KEY = '0') then
> 		move_up <= -50;
> 		end if;
> 		RGB <= "111";
> 		
> 		if (REVERSE = '1' and REVERSE1 = '0'  and REVERSE2 = '0' and Left_KEY = '0') then
> 		move_down <= 50;
> 		end if;
> 		RGB <= "111";
> 		
> 	-------------------------------------------------------------------------------------------------------------  3
> 			if (REVERSE = '0' and REVERSE1 = '1'  and REVERSE2 = '0' and Right_KEY = '0')then 
> 			move_right <= -132;
> 			end if;
> 			RGB <= "111";
> 			
> 			if (REVERSE = '0' and REVERSE1 = '1'  and REVERSE2 = '0' and Left_KEY = '0') then
> 			move_left <= 134;
> 			end if;
> 			RGB <= "111";
> 			
> 		if (REVERSE = '0' and REVERSE1 = '1'  and REVERSE2 = '0' and Up_KEY = '0') then
> 		move_up <= -150;
> 		end if;
> 		RGB <= "111";
> 		
> 		if (REVERSE = '0' and REVERSE1 = '1'  and REVERSE2 = '0' and Left_KEY = '0') then
> 		move_down <= 150;
> 		end if;
> 		RGB <= "111";
> 	------------------------------------------------------------------------------------------------------	4
> 				if (REVERSE = '1' and REVERSE1 = '1'  and REVERSE2 = '0' and Right_KEY = '0')then 
> 			move_right <= 132;
> 			end if;
> 			RGB <= "111";
> 			
> 			if (REVERSE = '1' and REVERSE1 = '1'  and REVERSE2 = '0' and Left_KEY = '0') then
> 			move_left <= -134;
> 			end if;
> 			RGB <= "111";
> 			
> 		if (REVERSE = '1' and REVERSE1 = '1'  and REVERSE2 = '0' and Up_KEY = '0') then
> 		move_up <= 150;
> 		end if;
> 		RGB <= "111";
> 		
> 		if (REVERSE = '1' and REVERSE1 = '1'  and REVERSE2 = '0' and Left_KEY = '0') then
> 		move_down <= -150;
> 		end if;
> 		RGB <= "111";
> 		
> 		--------------------------------------------------------------------------------------------------------------------- 5
> 		
> 		if (REVERSE = '0' and REVERSE1 = '0' and REVERSE2 = '1' and Right_KEY = '0')then 
> 	move_right <= 32;
> 	end if;
> 		RGB <= "111";
> 		
> 	if (REVERSE = '0' and REVERSE1 = '0'  and REVERSE2 = '1' and Left_KEY = '0') then
> 		move_left <= -34;
> 		end if;
> 		RGB <= "111";
> 		
> 		
> 		-------------------------------------------------------------------------------------------------------   6
> 		
> 		if (REVERSE = '1' and REVERSE1 = '0'  and REVERSE2 = '1' and Right_KEY = '0')then 
> 			move_right <= -32;
> 			end if;
> 			RGB <= "111";
> 			
> 		if (REVERSE = '1' and REVERSE1 = '0'  and REVERSE2 = '1' and Left_KEY = '0') then
> 			move_left <= 34;
> 			end if;
> 			RGB <= "111";
> 			
> 		
> 	-------------------------------------------------------------------------------------------------------------    7
> 			
> 		if (REVERSE = '0' and REVERSE1 = '1'  and REVERSE2 = '1' and Up_KEY = '0') then
> 		move_up <= -50;
> 		end if;
> 		RGB <= "111";
> 		
> 		if (REVERSE = '0' and REVERSE1 = '1'  and REVERSE2 = '1' and Left_KEY = '0') then
> 		move_down <= 50;
> 		end if;
> 		RGB <= "111";
> 	------------------------------------------------------------------------------------------------------	8
> 		if (REVERSE = '1' and REVERSE1 = '1'  and REVERSE2 = '1' and Up_KEY = '0') then
> 		move_up <= 50;
> 		end if;
> 		RGB <= "111";
> 		
> 		if (REVERSE = '1' and REVERSE1 = '1'  and REVERSE2 = '1' and Left_KEY = '0') then
> 		move_down <= -50;
> 		end if;
> 		RGB <= "111";

The code above is code that I wrote myself, though Ross Cortino gave me the hint of moving the square one pixel at a time



else
				RGB <= "000";
			end if;
		else
			RGB <= "000";
		end if;
		
	end if;
end process;

end Behavioral;


Dan Yokajty helped me with the pin assignments
> Pin Assignments:
> HSYNC            PIN_G13
> RBG[0]            PIN_D12
> RGB[1]            PIN_C9
> RBG[2]            PIN_H10
> VSYNC             PIN_C13
> CLK                  PIN_Y2
> RST                  PIN_AB28
> CLK_VGA        PIN_A12





