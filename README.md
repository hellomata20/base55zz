# base55zzimport time
from web3 import Web3
from math import pow

RPC_URL = "https://mainnet.base.org"

# Example pool (replace with actual Base pool)
POOL_ADDRESS = Web3.to_checksum_address(
    "0x88e6A0c2dDD26FEEb64F039a2c41296FcB3f5640"
)

RANGE_PERCENT = 0.02  # ±2%

POOL_ABI_MIN = [
    {
        "name": "slot0",
        "type": "function",
        "stateMutability": "view",
        "inputs": [],
        "outputs": [
            {"name": "sqrtPriceX96", "type": "uint160"},
            {"name": "tick", "type": "int24"},
            {"name": "observationIndex", "type": "uint16"},
            {"name": "observationCardinality", "type": "uint16"},
            {"name": "observationCardinalityNext", "type": "uint16"},
            {"name": "feeProtocol", "type": "uint8"},
            {"name": "unlocked", "type": "bool"},
        ],
    },
    {
        "name": "liquidity",
        "type": "function",
        "stateMutability": "view",
        "inputs": [],
        "outputs": [{"name": "", "type": "uint128"}],
    },
]


def tick_to_price(tick):
    return pow(1.0001, tick)


def main():
    w3 = Web3(Web3.HTTPProvider(RPC_URL))
    if not w3.is_connected():
        raise RuntimeError("Cannot connect to Base RPC")

    print("Connected to Base")

    pool = w3.eth.contract(address=POOL_ADDRESS, abi=POOL_ABI_MIN)

    while True:
        try:
            slot0 = pool.functions.slot0().call()
            current_tick = slot0[1]
            current_price = tick_to_price(current_tick)

            total_liquidity = pool.functions.liquidity().call()

            lower_price = current_price * (1 - RANGE_PERCENT)
            upper_price = current_price * (1 + RANGE_PERCENT)

            print("\n--- Liquidity Snapshot ---")
            print(f"Current tick: {current_tick}")
            print(f"Current price: {current_price}")
            print(f"Range: {lower_price} -> {upper_price}")
            print(f"Active liquidity: {total_liquidity}")

            # NOTE:
            # This is simplified. Real depth requires iterating ticks.
            # This prints active liquidity only.

            time.sleep(15)

        except Exception as e:
            print("Error:", str(e))
            time.sleep(5)


if __name__ == "__main__":
    main()
