//Time till warranty expiration
uint timeDifference;
uint private sixMonthPeriod = 15778463; //in seconds

string private eqA = "FD";
string private eqB = "LIS";
string private eqC  = "VD";
string private eqD  = "TS";
string[] public equipment = [eqA, eqB, eqC, eqD];

enum Status {
    Installed,
    Operational,
    Faulty,
    Confirmed_Fault,
    Rectified
}

//Identifying Installations
struct Installation{
    string vessel;
    address vesselAddress;
    string name;
    uint amount;
    Status status;
    uint time;
    bool valid;
}

Installation[] public install;

//Mapping the devices to the relevant amounts
mapping(string => uint256) public Price;

constructor (){
    owner = msg.sender;

    //Using Mapping, set prices of individual devices
    Price[eqA] = 5 ether;
    Price[eqB] = 2 ether;
    Price[eqC] = 10 ether;
    Price[eqD] = 16 ether;
}

modifier onlyOwner() {
    require(msg.sender == owner, "not owner");
    _;
}

//Specify event for notifications and data visibility
event Notify(string _party1, address _party2, string _message);

//Withdraw balance to account balance
function withdraw() public payable onlyOwner{
    payable(owner).transfer(address(this).balance);
}

//Get Owner's Eth Balance
function getBalance() public view onlyOwner returns(uint) {
    return address(this).balance;
}

//Set installed device credentials
function installDevice(string memory _name, string memory _vessel, address _vesselAddress) private{
    install.push(Installation({name: _name, vessel: _vessel, status: Status.Installed, 
    amount: Price[_name], time: block.timestamp, valid: true, vesselAddress: _vesselAddress}));
}

//Install devices for vessels
function vesselToInstall(string memory _vessel, address _vesselAddress) public payable{
    for (uint i = 0; i < equipment.length; i++) 
    {
        installDevice(equipment[i], _vessel, _vesselAddress);
    }
}

function updateDevice(uint _index, string memory _name, Status _status) public onlyOwner{
    Installation storage install = install[_index];
    install.status = _status;
    install.name = _name;
}

// Function to check if 6 months have passed since installation and update the value
function chechWarantyValidity(uint _index) public returns (uint){
    // Calculate the time difference since installation
    Installation storage install = install[_index];
    timeDifference = block.timestamp - install.time;
    // Check if 6 months (approximately 15778463seconds) have passed
    if (timeDifference >= sixMonthPeriod) {
        // Update the value
        install.valid = false;
    }
    return timeDifference;
}

//Refund the specific device's amount upon failure
function refund(uint _index) public payable onlyOwner{
    Installation storage install = install[_index];

    uint256 amount = install.amount;
    require(msg.value >= amount, "Not enough Ether sent");
    //Send the payment
    if (install.status == Status.Confirmed_Fault && install.valid){
        (bool sent, bytes memory data) = install.vesselAddress.call{value: amount}("");
        require(sent, "Failed to send Ether");
        emit Notify(install.vessel, owner, string.concat("Amount Refunded Successfully"));
    }
    else{
        emit Notify(install.vessel, owner, "Transaction could not be completed because device is not confirmed as faulty");
    }
}

function identifyDevice(uint _index) public view returns (string memory name, string memory vessel, address vesselAddress, Status status, bool valid) {
    Installation storage install = install[_index];
    return (install.name, install.vessel, install.vesselAddress, install.status, install.valid);
}

// Update The Device Status
function updateDeviceStatus(uint _index, Status _status) public onlyOwner{
    Installation storage install = install[_index];
    install.status = _status;
    emit Notify(install.vessel, owner, string.concat(install.name,"Device status updated"));
}

// Report a Fault
function reportFault(uint _index) public{
    Installation storage install = install[_index];
    install.status = Status.Faulty;
    emit Notify(install.vessel, owner, string.concat(install.name,"Device is reported as Faulty"));
}


// Comfirm thAT fault is true
function confirmFault(uint _index) public onlyOwner{
    Installation storage install = install[_index];
    install.status = Status.Confirmed_Fault;
    emit Notify(install.vessel, owner, "Fault marked as Confirmed");
}

//Vessel Owner pays for device:
// Function to get the total price of all devices
function getTotalPrice() private view returns (uint256) {
    return Price[eqA] + Price[eqB] + Price[eqC] + Price[eqD];
}

// Function to get the total price of all devices in ether
function getTotalPriceInEther() public view returns (uint256) {
    uint256 totalPriceInWei = getTotalPrice();
    uint256 totalPriceInEther = totalPriceInWei / 1 ether;
    return totalPriceInEther;
}

function payForDevice() public payable {
    uint256 amount = getTotalPrice();
    require(msg.value >= amount, "Not enough Ether sent");

    // Sending the specified amount to the owner
    (bool sent, bytes memory data) = owner.call{value: amount}("");
    require(sent, "Failed to send Ether");
    
    // Return excess ether if sent more than required
    if (msg.value > amount) {
        uint256 excessAmount = msg.value - amount;
        (sent, data) = msg.sender.call{value: excessAmount}("");
        require(sent, "Failed to return excess Ether");
    }
}