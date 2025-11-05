# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

aws-mon-linux is a bash script that collects Linux system performance metrics and reports them to Amazon CloudWatch as custom metrics. It's designed to run on EC2 instances and provides an alternative to Amazon's official CloudWatch Monitoring Scripts, with simpler bash-based implementation.

The script is compatible with Amazon Linux, RHEL, and Ubuntu Server distributions.

## Development Commands

### Testing the Script

Since this is a bash script with no build process or test suite, testing is done by running the script with verification flags:

```bash
# Dry run without posting to CloudWatch (recommended for testing)
./aws-mon.sh --mem-util --verify --verbose

# Test all metrics without posting
./aws-mon.sh --all-items --disk-path=/ --verify --verbose

# Debug mode to see raw command outputs
./aws-mon.sh --mem-util --debug --verbose
```

### Running the Script

```bash
# Make the script executable (if needed)
chmod +x aws-mon.sh

# Basic execution (requires AWS CLI configured)
./aws-mon.sh --mem-util --mem-used --mem-avail

# With specific AWS profile
./aws-mon.sh --mem-util --profile myprofile

# For auto scaling groups
./aws-mon.sh --all-items --disk-path=/ --autoscale MY_ASG_NAME
```

## Architecture

### Single Script Structure

The entire functionality is contained in `aws-mon.sh` with these main sections:

1. **Initial Settings (lines 17-28)**: Retrieves EC2 instance metadata from the EC2 metadata service (169.254.169.254) to get instance ID, security group, availability zone, and region.

2. **Option Parsing (lines 84-261)**: Uses `getopt` to parse command-line arguments and set flags for which metrics to collect.

3. **Data Collection (lines 267-270)**: Executes system commands once at the start:
   - `/proc/loadavg` for load averages
   - `vmstat -n 1 2` for CPU and system metrics (IMPORTANT: uses 2nd line for current stats)
   - `/proc/meminfo` for memory information
   - `df -k -l -P` for disk space

4. **Metric Calculation and Reporting (lines 353-591)**: Processes the collected data and calls `aws cloudwatch put-metric-data` for each requested metric.

### Critical Implementation Details

**CPU Metrics from vmstat**: The script runs `vmstat -n 1 2` and uses `tail -1` to get the **second line** of output. The first line of vmstat output contains averages since boot, while the second line contains current statistics. This is a bug fix implemented in commit b63b30a.

**Memory Calculation**: By default, cached and buffer memory is counted as available. Use `--mem-used-incl-cache-buff` to count cached/buffered memory as used instead.

**CloudWatch Dimensions**: Metrics are sent with either:
- `InstanceId=$instanceid` dimension (default)
- `AutoScalingGroupName=$AUTOSCALE` dimension (when `--autoscale` is used)

**Cron Execution**: When `--from-cron` is specified, the script sleeps for a random 1-20 seconds to avoid a thundering herd problem when multiple instances run the script at the same minute boundary.

### Dependencies

Required system commands:
- `aws` (AWS CLI) - must be installed and configured
- `wget` - for EC2 metadata retrieval
- `vmstat` - for CPU/system metrics
- `cat` - for reading /proc files
- `df` - for disk metrics

The script runs on EC2 instances where the metadata service (169.254.169.254) is available.

## Common Modifications

### Adding New Metrics

To add a new metric:
1. Add option parsing in the getopts section (around line 84)
2. Add a flag variable initialization (around line 89-119)
3. Add the metric collection logic in the main section (after line 320)
4. Follow the pattern: collect data, check VERBOSE flag, check VERIFY flag, then call `aws cloudwatch put-metric-data`

### Changing Namespace

The CloudWatch namespace is hardcoded to `System/Detail/Linux` on line 330. Modify `CLOUDWATCH_OPTS` to change this.

### Unit Conversions

Unit conversion constants are defined at lines 34-36:
- KILO=1024
- MEGA=1048576
- GIGA=1073741824

These are used throughout for memory and disk space conversions.

## AWS Configuration

The script requires AWS CLI to be configured with credentials that have `cloudwatch:PutMetricData` permissions. Configure using:

```bash
aws configure
```

Or use `--profile` flag to specify a named profile from `~/.aws/credentials`.
