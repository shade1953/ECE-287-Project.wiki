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
			  CLK_VGA : out STD_LOGIC;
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

> CLK_VGA <= clk25;<